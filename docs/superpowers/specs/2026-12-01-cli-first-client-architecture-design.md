# CLI 优先的客户端架构

本文定义 Conduit 客户端的分层、模块边界和验证方式。文中只写不易变的内容：问题、决策、边界和约束。进度和完成情况看 `git log`，不在本文跟踪。

## 1. 问题

Conduit 要解决的是服主与玩家之间的断层：服主在 VPS 上开模组服，朋友点一条链接就能同步模组、启动游戏、进服。产品因此由两半组成：管理服务器，以及在本地启动游戏。

现有客户端只有一个 Compose Desktop 应用，它有两个结构性问题：

1. **客户端逻辑没有独立的位置。** 会话管理、配对持久化、WebSocket 事件分发、多步操作流程都写在 `desktop` 模块里，一部分在 ViewModel，一部分在 composable。换一种前端就得重写一遍，也没法脱离界面单独测试。
2. **端到端验证要靠界面。** 想确认前后端合在一起能用，只能启动 GUI 去点。界面一旦有 bug，验证就停了，而且无法自动化。`desktop` 现有测试全部走 MockEngine，从未连过真实 daemon。

本设计先解决这两点。客户端的视觉质量、本地启动游戏和账户不在本文范围内，见第 9 节。

## 2. 目标

- 客户端逻辑集中在一个不依赖任何 UI 框架的模块里，任何前端都能直接使用。
- 前端只负责输入和呈现。第一个前端是 CLI，GUI 之后在同一套核心上长出来。
- 前后端的端到端行为可以在 CI 里自动验证：真实 daemon、真实客户端代码，不需要窗口、截图或模拟鼠标。

## 3. 参考

DeepSeek Harness（`dsh`）把核心做成 `dsh-base`，web、headless、ACP、SDK 都是叠在它上面的前端，还有多个第三方终端前端在没有官方支持的情况下接了上去。这说明核心和前端确实可以解耦，而且 headless 驱动可以做成一等公民。

我们借用它的分层思想，不照搬它的运行时插件组合机制。Kotlin/JVM 没有等价的插件体系，用 Gradle 模块依赖就够了。

## 4. 分层

```
shared-core     协议层：DTO、ConduitApiClient、ConduitWsClient、下载客户端
    ↑
client-core     客户端核心：配置与凭据、连接、事件流、任务等待、多步操作
    ↑
cli             第一个前端：解析参数、调用 client-core、渲染输出
（GUI / Web）    之后新建，同样只依赖 client-core

daemon          服务端，只依赖 shared-core
```

依赖方向只向下。`client-core` 不依赖任何前端，前端之间互不依赖，`daemon` 与客户端之间只通过 `docs/api-protocol.md` 定义的协议通信。

### 划界规则

**如果第二个前端也要实现同样的逻辑，它就属于 `client-core`。** 只有输入解析、呈现和导航留在前端。

| 属于 client-core | 属于前端 |
|---|---|
| 已配对 daemon 的保存与选择 | 命令行参数、快捷键、表单输入 |
| 配对并持久化凭据 | 表格、颜色、进度条、JSON 输出 |
| 建立与关闭 WebSocket 连接、管理订阅 | 页面、标签页、对话框、导航 |
| 等待长任务完成 | 未保存修改的拦截、搜索框过滤 |
| 多步操作（如创建实例后安装加载器） | 屏幕级状态机（GUI 的 ViewModel） |
| 控制台输出的订阅与缓冲 | 进程退出码 |

GUI 回来时，它的 ViewModel 写在 GUI 模块里，建在 `client-core` 之上。`client-core` 不持有屏幕状态，因此不需要 `androidx.lifecycle.ViewModel`。

## 5. 决策

### D1 新增 `client-core` 模块

`client-core` 是 JVM 模块，依赖 `shared-core`，不依赖 Compose 或任何 CLI 库，也不使用 Koin。依赖关系由前端在入口处手工组装。`shared-core` 目前以 `api` 方式传递了 `koin-core`，但它自己没有代码用到 Koin，这项依赖随 D9 一起删除。

它目前只面向 JVM，因为它依赖的 `ConduitApiClient` 和 `ConduitWsClient` 都在 `shared-core/jvmMain`。将来做 Web 前端，需要先把这两个客户端移到 `commonMain`。阻碍只有三处：`engine.cio`、`java.io.Closeable`、`slf4j`。这项迁移不在本文范围内。

### D2 不对 `ConduitApiClient` 做一对一包装

`ConduitApiClient` 覆盖了大部分 REST 端点。`client-core` 直接把它交给前端做普通的增删改查，只在有客户端逻辑的地方加一层：配对、daemon 选择、事件流、任务等待、多步操作。给 44 个方法各写一个转发函数只会增加维护量。

客户端目前缺少设备管理、更新实例和整合包相关的方法。CLI 用到哪个，就先在 `ConduitApiClient` 里补哪个。

### D3 接口按领域动作表达

`client-core` 的公开接口按领域动作命名，例如 `createInstance(spec)`、`awaitTask(taskId)`、`console(instanceId)`，不按命令或屏幕命名。约束如下：

- 返回数据、`Flow` 或异常；不打印、不读终端、不退出进程。
- 取消走协程取消。长任务返回 taskId，取消时调用 daemon 的取消端点。
- 错误分两类：daemon 返回的错误沿用 `ConduitApiException`（带协议错误码）；本地错误（未配对、找不到 daemon、配置文件损坏）用 `client-core` 自己的异常类型。

这样 CLI 和 GUI 都能直接用同一套接口。按命令设计的接口（如 `runStart(args)`）GUI 用不了。

### D4 配置与连接分开

旧的 `DaemonManager` 一启动就为每个已配对 daemon 建立常驻 WebSocket 连接。这是为同时监视多个 daemon 的三栏界面设计的。大多数 CLI 命令只需要读配置、发一个请求、打印结果。

`client-core` 因此拆成两部分：

- **配置**：读写已配对 daemon 的列表，每项包含 id、名称、地址和 token，并按名称或 id 解析出一个 daemon。支持多个 daemon，旧实现里重启后只剩一个 daemon 的缺陷不再存在。
- **连接**：只有需要实时事件时（例如跟随控制台）才建立 WebSocket 连接，用完就关闭。WebSocket 客户端通过工厂注入，不再像旧 `DaemonSession` 那样在内部写死 `new`。

GUI 需要常驻连接时，在这两部分之上自己维护连接的生命周期。

### D5 配置位置与凭据保存

- 默认目录是 `~/.conduit/`，可以用 `CONDUIT_CONFIG_DIR` 覆盖。测试靠这个变量把配置隔离到临时目录。
- token 明文存在配置文件里。POSIX 系统上文件权限设为 `600`；Windows 依赖用户目录的默认 ACL。接入系统钥匙串以后再做。
- 写文件采用先写临时文件、再原子替换的方式。文件损坏时报错，不静默重建，避免一次写盘失败丢掉所有配对。
- 任何输出（包括 `--json` 和错误信息）都不包含 token。
- 不迁移旧桌面端的 `~/.conduit/session.json`。

### D6 长任务的等待方式

下载 server.jar、安装加载器、构建整合包都是长任务：daemon 立即返回 taskId，任务在后台执行。

协议增加 `GET /api/v1/tasks/{taskId}`，返回任务的类型、所属实例、状态（`running`、`done`、`error`、`cancelled`）、进度和消息。任务状态的 DTO 放在 `shared-core`，daemon 改为使用它。

`awaitTask` 只以这个端点为准：先查询一次，任务未结束就按固定间隔继续查询，直到进入终态。进度也取自同一个响应。这样等待任务不需要 WebSocket，也不存在「任务在客户端连上 WebSocket 之前就结束」的竞态。WebSocket 的 `task.progress` 和 `task.completed` 留给需要即时刷新的前端使用，正确性不依赖它们。

daemon 只在内存里保存任务：重启后全部丢失，已结束的任务在总数超过 100 个时会被清理。查询返回 404 时，`awaitTask` 报告任务已不存在。多步操作（如创建实例）遇到这种情况时，改查相关资源的状态来判断结果。

### D7 CLI 使用 Clikt

CLI 模块使用 [Clikt](https://github.com/ajalt/clikt)。它是目前 Kotlin 上的事实标准，支持嵌套子命令、类型化参数和补全脚本，并自带 `CliktCommand.test()`，可以在进程内运行命令并拿到 stdout、stderr 和退出码。`kotlinx-cli` 自 2023 年起已不再维护。

版本用 5.1.0。它用 Kotlin 2.3 构建，与仓库一致。5.2.x 用 Kotlin 2.4 构建，等仓库升级 Kotlin 后再跟进。

CLI 通过 Gradle `application` 插件的 `installDist` 分发，会同时生成 Windows 和 POSIX 启动脚本。原生镜像不在本文范围内。

### D8 CLI 输出约定

- stdout 只输出数据；进度、提示和错误输出到 stderr。这样输出可以接管道。
- 默认输出人类可读的格式。加 `--json` 时输出 `shared-core` DTO 的 JSON，字段与协议一致，可以直接用于脚本和测试断言。
- 退出码：`0` 表示成功；`1` 表示 daemon 返回错误或本地错误，错误信息带协议错误码；`2` 表示用法错误；`3` 表示无法连接 daemon。Clikt 默认用 `1` 表示用法错误，需要在入口处改成 `2`，让脚本能区分「参数写错」和「操作失败」。
- 全局参数 `--daemon <名称或 id>` 用来选择 daemon，也可以用环境变量 `CONDUIT_DAEMON`。只配对了一个 daemon 时可以省略。

### D9 删除 desktop 和 web 模块

GUI 代码全部清理后，`desktop` 只剩空壳；`web` 本来就只有 16 行占位。空模块仍会拉取 Compose 和 Wasm 工具链，拖慢构建，所以两个模块都直接删除，并从 `settings.gradle.kts` 移除。代码保留在 git 历史里，GUI 开工时再新建模块。

只有它们使用的依赖一并删除：Compose 插件、Koin、navigation-compose、lifecycle、`kotlinx-coroutines-swing`、mockk，以及 `shared-core` 以 `api` 方式传递的 `koin-core`。`shared-core` 的 `wasmJs` target 保留，它能在编译期拦住混进 `commonMain` 的 JVM 专属代码。

删除前先把值得保留的逻辑迁到 `client-core`：

| 来源 | 处理 |
|---|---|
| `DaemonManager` 的配对持久化 | 按 D4、D5 重写为支持多个 daemon 的配置 |
| `DaemonSession` 的控制台缓冲 | 迁入控制台事件流 |
| `CreateInstanceViewModel` 的两步创建（先创建实例，再安装加载器） | 迁为 `createInstance(spec)`，并把长任务交给 D6 |
| `InstanceDetailViewModel` 的 WebSocket 事件分发 | 迁入事件流，去掉 `delay(500)` 等连接的兼容写法和静默吞异常 |
| 屏幕状态、导航、未保存拦截、搜索过滤、`InstanceListViewModel` 的分组视图 | 丢弃 |
| 其余 ViewModel 里的单次 API 调用 | 丢弃，CLI 直接调用 `ConduitApiClient` |

### D10 daemon 只做客户端需要的改动

本设计不重组 daemon。审计发现的 daemon 正确性问题（WebSocket token 写入访问日志、非原子写入、并发创建实例的竞态等）另行处理。本设计对 daemon 的改动只有：

- 增加 `GET /api/v1/tasks/{taskId}`（D6）。
- 增加 `conduitd pair`，并取消未认证的首次配对（D11）。
- 把测试工具抽成 `daemon` 的 test fixtures（第 7 节）。
- 修正 `api-protocol.md` 与实现不一致的地方。CLI 以协议为准实现，协议必须可信。

协议的改动先改文档，再改实现。

### D11 配对码由服务器上的 `conduitd pair` 生成

daemon 的可执行文件叫 `conduitd`，客户端 CLI 叫 `conduit`。两者分开发布：daemon 跑在 VPS 上，客户端跑在服主和玩家的电脑上，谁都不需要对方的依赖。`conduitd` 有两个子命令，同样用 Clikt 实现：`serve` 启动服务，不带子命令时默认执行它；`pair` 生成配对码并打印到 stdout。

`pair` 是独立进程，而 daemon 目前把待确认的配对码放在进程内存里，`pair` 没法把配对码交给它。因此待确认的配对码改存在数据目录里的一个文件中：`conduitd pair` 和 `POST /api/v1/pair/initiate` 写同一个文件，`POST /api/v1/pair/confirm` 读取后删除。同一时间只有一个待确认的配对码，新生成的会覆盖旧的，有效期仍是 5 分钟。文件采用原子替换写入，POSIX 系统上权限设为 `600`。

这样以「能登录服务器并访问数据目录」作为服主身份的证明，不新增网络接口。`pair` 必须使用与运行中的 daemon 相同的数据目录。目前默认目录 `conduit-data` 是相对当前工作目录的，所以 `serve` 和 `pair` 都增加 `--data-dir` 选项，并继续支持 `CONDUIT_DATA_DIR`。

有了 `conduitd pair`，就取消首次配对时的 setup mode。目前 daemon 在没有配对设备时，允许任何能连上端口的人调用 `initiate`，响应里直接带回配对码，对方接着调用 `confirm` 就能拿到 token。从 daemon 启动到服主完成配对，这个窗口一直开着。改动后，`initiate` 一律需要认证，首次配对只能通过 `conduitd pair` 完成；已配对的客户端仍可以用 `initiate` 为新设备生成配对码。

## 6. CLI 命令

命令按资源组织，对应协议的各个章节：

```
conduit daemon add <url> --code <配对码> [--name <名称>]
conduit daemon list | remove <daemon> | pair-code
conduit instance list | show <id> | create ... | delete <id>
conduit server start | stop | restart | kill | status <id>
conduit console <id> [--follow]
conduit console send <id> <command>
conduit mods list | add | remove | enable | disable <id> ...
conduit files ls | put | rm | mkdir <id> ...
conduit properties get | set <id> ...
conduit java list
conduit task cancel <taskId>
```

- `daemon add` 使用的配对码有两个来源：服务器上的 `conduitd pair`，或另一台已配对客户端上的 `daemon pair-code`（对应 `POST /api/v1/pair/initiate`）。首次配对只能用前者。
- 会产生长任务的命令默认等到任务完成，并在 stderr 显示进度。加 `--no-wait` 时直接返回 taskId。
- `console --follow` 持续输出控制台，直到用户按 Ctrl-C。

命令的实现顺序在各个 plan 里确定。

## 7. 验证

验证分三层，都不需要窗口。

| 层 | 驱动方式 | 验证内容 |
|---|---|---|
| daemon | 现有测试，保持不变 | 路由、服务、存储、进程生命周期 |
| client-core | 在测试里启动真实 daemon，用真实 `client-core` 调用 | 配对与持久化、多步操作、任务等待、事件流、断线重连 |
| cli | `CliktCommand.test()` 连接真实 daemon | 参数解析、输出格式、退出码；只覆盖主要路径 |

测试里的真实 daemon 这样搭建：

- 直接调用生产代码里的 `Application.module(...)`，绑定端口 `0`，再用 `resolvedConnectors()` 取得实际端口。不用「先用 `ServerSocket(0)` 占一个端口、释放后再绑定」的写法，它在并行测试时会偶发抢端口。
- Mojang、Modrinth、加载器等外部服务用 MockEngine 替换。
- Minecraft 服务端进程用现有的 `MockMcServer` 一类假主类替代，以 `-cp java.class.path` 启动。
- 上述工具从 `daemon/src/test` 移到 `daemon` 的 test fixtures，`client-core` 和 `cli` 的测试通过 `testFixtures(project(":daemon"))` 使用。`daemon` 自己的测试同样改用 fixtures，保证只有一份。
- 每个测试使用独立的临时数据目录和 `CONDUIT_CONFIG_DIR`。
- 配对测试在同一个临时数据目录上调用 `conduitd pair` 的实现生成配对码，再用客户端完成配对，验证配对码经文件交给运行中 daemon 的过程。

测试等待异步结果时，一律等待具体的事件或状态，并设置超时；不写固定时长的 `delay`。

## 8. 文档策略

仓库里的文档只写不易变的内容。进度和阶段信息从代码与 `git log` 得到，不手工维护。

| 内容 | 位置 |
|---|---|
| 项目定位、non-goals、工程约定 | `AGENTS.md` |
| API 协议 | `docs/api-protocol.md`，并用测试检查协议里的端点清单与 daemon 实际注册的路由一致 |
| 架构决策 | `docs/superpowers/specs/`，写下后不再修改；决策变了就写新文档，并在开头注明取代哪一份 |
| 实施计划 | `docs/superpowers/plans/`，只在本地使用，不提交 |
| 进度 | `git log` |

本设计落地时同步调整：

- 删除 `docs/progress.md` 和 `docs/progress-archive.md`。
- `AGENTS.md` 删除「当前开发阶段」，并按本文更新架构、模块布局和技术栈。
- `README.md` 的状态段不再手写端点数和测试数。
- `docs/architecture-notes.md` 只保留外部项目调研等长期有效的结论，其余内容以本文为准。

## 9. 不在范围内

- GUI 和 Web 前端的实现。
- 本地启动游戏和 Microsoft 账户，会单独设计。以下边界现在就确定：启动游戏在玩家本机进行，属于客户端一侧；账户 token 只保存在本机，任何情况下都不发送给 daemon。
- 把 `ConduitApiClient` 和 `ConduitWsClient` 移到 `commonMain`（见 D1）。
- daemon 的重组和正确性修复（见 D10）。
- CLI 的原生镜像和安装包。
