# 开发与验证

使用 JDK 21 和 Android SDK API 37。通过本地 `local.properties` 的 `sdk.dir` 或 `ANDROID_HOME` 指定 SDK，在仓库根目录执行：

```sh
./gradlew :ui-list:testDebugUnitTest :ui-list:assembleDebug :ui-list:detekt
```

## Gradle 并行构建

默认开启跨项目并行，最多 4 个 worker；不设置 `Test.maxParallelForks`，保留 Gradle 默认的单 fork。Gradle daemon 的 4 GiB 堆限制不包含测试 JVM、Kotlin daemon 和其他 worker。内存较小的环境可用 `--max-workers=2`，或用 `--no-parallel` 退回串行。

各模块的编译、KSP 生成代码、测试和 Kover 报告使用各自的 `build/` 目录。根 Kover 报告通过项目依赖汇总 10 个库模块，示例应用不计入覆盖率。

`connected*AndroidTest` 任务共用一个独占 build service，同一次 Gradle 调用中不会同时占用设备。CI 的 `connectedCheck` 也显式传入 `--no-parallel`。同一设备上的独立 Gradle 调用和其他项目测试需要串行执行。

### 重现性能与内存对比

安装 Python 3.11+ 和 `psutil`，先运行一次两个编译器模块的测试，预下载依赖，然后运行：

```sh
./gradlew :ext-func-compiler:test :ui-list-annotation-compiler-ksp:test
python tools/benchmark-gradle.py --repeats 3 --workers 4
```

输出位于 `build/parallel-benchmark/`：每次调用的完整日志与 `results.json`。脚本交替串行/并行顺序，使用相同任务和 worker 数。冷缓存清除两个编译器及三个依赖模块的构建产物，禁用 Gradle 构建缓存和配置缓存；热缓存保留刚生成的编译产物，使用任务级 `--rerun` 强制执行两个测试。两者均不清除下载依赖或系统文件缓存。此处的热缓存衡量复用编译产物后的实际测试，不代表全部任务 UP-TO-DATE 的空跑或 FROM-CACHE 恢复性能。

每次使用独立的单次 Gradle daemon，并用临时 Kotlin daemon registry 隔离其他构建；保留默认的独立 Kotlin 编译进程和 JVM 堆设置，记录冷构建是否确实启动了该进程。因此测量不包含 daemon/JIT 热身复用收益。每 200 ms 对本次启动的进程树采样，记录同时刻的工作集总和（RSS）和 Windows private bytes 总和的峰值，不把不同进程各自的历史峰值相加；RSS 可能重复计算共享页。非 Windows 系统记录 USS 作为独占内存指标。测试任务的真实起止时间用于计算重叠量，JUnit XML 必须存在且无失败，并按轮次保存副本。短于采样间隔的内存尖峰可能遗漏。

共享机器的其他任务会影响耗时与可用内存，解读结果时应同时查看 `min_system_available_mib`，并在目标 CI 机器上复测。初次开启跨项目并行时的内存预算、实测数据和回归验证见 [PR #41](https://github.com/storytellerF/common-ui-list/pull/41)。

## Detekt

Detekt 默认只读，可与编译、测试在同一次 Gradle 调用中执行。需要修复格式时，显式运行 `./gradlew detekt --auto-correct`，并避免与读取同一源码的任务重叠。`excludeCorrectable: false` 会报告当次发现的可修复违规，自动修复后仍可能返回失败。修复后重新验证编译和测试，并运行普通 Detekt 确认通过。

各模块的 Detekt 分析和 baseline 生成任务共用一个独占 build service。构建脚本为各模块配置同一个 baseline 路径 `config/detekt/baseline.xml`。生成时应显式选择单个模块的 baseline 任务并审查差异，多模块依次写入会覆盖前面的结果。SARIF 汇总等待本次调度的全部 Detekt 分析任务结束，输出位于 `build/reports/detekt/merge.sarif`。

Detekt 内部 AST 并行默认开启。`--no-parallel` 只关闭 Gradle 跨项目并行，Gradle 的 worker 上限也不控制 AST 并行线程数。开启 AST 并行的基准、适用范围和报告一致性验证见 [PR #44](https://github.com/storytellerF/common-ui-list/pull/44)。

## ViewHolder 生命周期

`AbstractViewHolder` 在 RecyclerView attach 时监听所属 Fragment 的 Lifecycle；没有 Fragment 时使用 ComponentActivity。宿主 START/RESUME/PAUSE/STOP 驱动 holder 的内部 Lifecycle。STOP 保留监听，以便宿主恢复时接收 START；回收或宿主 DESTROY 时移除监听并销毁内部 owner。

注册时必须保存实际的 Lifecycle，解绑时使用同一个对象。回收的行视图可能已经离开 Fragment 的 view tree，再从 `itemView` 查找 owner 会回退到 Activity，导致 Fragment 上残留 observer。生命周期回调不应再次从视图查找 owner 或重新注册 observer。

Fragment 中的数据订阅仍应使用 `viewLifecycleOwner`，adapter 应按 view lifecycle 创建和清理。这与 holder 内部的 observer 管理独立，不能替代库自身的解绑。

`AbstractViewHolderTest` 覆盖行视图脱离父树后回收、宿主恢复与销毁。`FragmentGridNavigationTest` 使用真实 RecyclerView 和 FragmentManager，覆盖列表切换到网格后压入子 Fragment，再返回原网格。两者固定使用 Robolectric API 36；测试 JVM 的 `jdk.internal.access` 导出仅用于 Robolectric 的 shared-memory 初始化，不用于运行时库或应用。

## KSP 校验与 Gradle 弃用诊断

两个编译器显式使用 `validate(enableNewFeatures = false)`，保留迁移前旧重载的校验行为。
生成器暂未支持 context parameters 和 explicit backing fields。支持这些语言特性时，应一起更新校验选项、生成器及对应测试。

生成文件会聚合同一批符号。若本轮存在不可解析的符号，两个处理器均返回整批源符号，暂不写文件；
下一轮重新获取符号，避免漏掉已有效的事件或生成部分文件后重复写入。测试使用另一轮生成的类型别名验证恢复，
并覆盖始终无法解析时不生成 builder、有效与无效符号混合、原有 golden 输出和生成回调行为。

验证命令：

```sh
./gradlew :ext-func-compiler:test :ui-list-annotation-compiler-ksp:test :ext-func-compiler:detekt --no-auto-correct :ui-list-annotation-compiler-ksp:detekt --no-auto-correct --no-parallel
./gradlew help --warning-mode all --no-configuration-cache -Dorg.gradle.deprecation.trace=true
```

展开弃用调用栈后，可能看到 Detekt 1.23.8 的内部调用 `ReportingExtension.file(String)` 和 `Configuration.setVisible(boolean)`，分别计划在 Gradle 10 和 Gradle 11 移除。升级 Detekt 时需同时验证规则、格式化插件、baseline 和 SARIF 汇总。KSP 迁移、当时的本地发布验证及完整弃用来源见 [PR #42](https://github.com/storytellerF/common-ui-list/pull/42)。
