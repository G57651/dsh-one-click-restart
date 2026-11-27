# @dsh-restart/one-click-restart

![Release](https://img.shields.io/github/v/release/G57651/dsh-one-click-restart)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-macOS%20%7C%20Windows-2EA043)
![License](https://img.shields.io/github/license/G57651/dsh-one-click-restart)

一键重启 DeepSeek Harness：侧边栏「重启 Harness」按钮 + 模型可调用的 `restart_harness` 工具，在应用退出后由一个**独立守护进程**把它重新拉起。

<!-- 注：本仓库的 lib/ 是随源码一同提交的预构建产物，这样 `dsh plugin add github:...` 才能开箱即用（git 安装不会执行构建脚本）。改动 src/ 后必须重新构建并提交 lib/。 -->

## 安装

**方式一（推荐，一条命令）**——直接装 GitHub 仓库，仓库已含预构建产物：

```sh
dsh plugin --profile <你的 profile> add github:G57651/dsh-one-click-restart
```

**方式二**——下载 [Releases](https://github.com/G57651/dsh-one-click-restart/releases) 里的 `.tgz`：

```sh
dsh plugin --profile <你的 profile> add ./dsh-restart-one-click-restart-0.3.2.tgz
```

装完**重启一次 DSH**。之后侧边栏左下角（Settings 上方）会出现「重启 Harness」。

> 两种方式都**不需要** npm、不需要联网装任何依赖、也不需要你手动批准任何构建脚本（插件没有 `prepare` 钩子）。

## 平台支持（请先读这一段）

| 运行面 | 状态 |
|---|---|
| **macOS 桌面端** | ✅ 已实测：点击 → 应用整体退出 → 自动重新拉起 |
| **Windows 桌面端** | ✅ 已适配：watchdog 的退出/拉起链路在 Windows 11 上以真实 GUI 进程完成自动化验证（优雅 WM_CLOSE 退出、滞留强杀升级、重新拉起、免配置解析）。完整 DSH 桌面链路（按钮 → 重启）欢迎真机反馈 |
| **web / headless**（`dsh web`） | ✅ 已实测（macOS）；Windows headless 见下方配置说明 |
| Linux 桌面端 | ⚠️ **未验证**。会走 web 路径（`ctx.appExit`），但自动化拉起仍是 macOS 的 `open -a`，在 Linux 上不可用 |

- macOS 桌面端：watchdog 用 AppleScript quit 事件优雅退出整个应用，随后以 `open -n`（强制新实例）按 bundle 路径拉起——不再依赖应用名解析，也不怕 LaunchServices 还挂着刚退出的旧注册。退出等待改用 PID 存活轮询（40ms 粒度、进程内 `kill(pid,0)`），quit 事件发出后不再等它的回执而是并行开始轮询，原先「退出后固定等 1 秒」的死时间已取消。watchdog 自身耗时实测中位数 **1754ms → 851ms**（Calculator.app，5/5 成功）。
- **Windows 桌面端**：watchdog 用 `taskkill /IM`（不带 `/F`）向应用窗口发送 WM_CLOSE（等同正常关闭），滞留则按 PID 升级为 `taskkill /F` 强杀，最后经 `cmd /c start` 以与用户双击一致的方式重新拉起应用 exe（窗口正常显示，不会缩进托盘）。零配置可用：桌面宿主有两种形态（utilityProcess / fork 出的 node 子进程，随启动而异），插件都会把当前运行的应用 exe 传给 watchdog。托盘常驻（无窗口）的应用收不到 WM_CLOSE，Windows 宽限默认只有 1 秒即转强杀，点击到进程组替换约 3.4 秒、到窗口恢复约 7.5 秒（含应用自身启动）。
- Windows **headless**（`dsh web`）没有"当前运行的 exe"可依据，watchdog 依次尝试：`appBundlePath` 配置 → `%LOCALAPPDATA%\Programs\<appName>\` 与 Program Files 下的 `<appName>.exe` → 注册表 `App Paths`。都找不到时立即失败并提示设置 `appBundlePath`。
- Windows 上 watchdog 与应用是**同一个 exe 镜像**（宿主是 Electron utility process），所有进程枚举都会排除 watchdog 自身，强杀只按 PID 执行、绝不使用 `taskkill /IM /F`。

## 兼容性

- 声明 `engines.dsh: ^0.2.0-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3`，peer 依赖 `@deepseek-ai/dsh-tools: ^0.1.7-rc.1 || ^0.2.0-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3`，支持 DSH 0.1.7-rc.x、0.2.0-rc.x 与 0.2.1-rc.x（已在 0.2.1-rc.3 上实测）。
- DSH（0.2.0 起）会主动检查插件声明的 `@deepseek-ai/dsh-*` peer：版本不匹配时，**安装会被直接拒绝或回滚**，已装的插件行会被置为 `disabled`（表现为「插件没生效」而不是报错）。检查由 app-boot 的 `evaluatePluginCompatibility` 执行，它用 `semver.satisfies(runtime, range, { includePrerelease: true })` 比较——预发布版本参与范围匹配，所以 `^0.2.0-rc.1` 能匹配 0.2.1-rc.2。但同样的范围在**不带** `includePrerelease` 的工具里（如 pnpm 默认的 peer 提示）会被判为不满足，因此两个范围都显式写上了 `^0.2.1-rc.2`。
- 这是有意为之：客户端 bundle 依赖宿主的模块表与 sidebar slot 契约，这些都随 DSH 版本变化，而宿主**不对客户端产物做任何版本检查**。宁可让不兼容在安装期报错，也不让它在运行时炸。
- DSH 发布更新的 0.2.x / 0.3.0 时本插件需要再次跟进 peer 范围。届时可用 `dsh plugin --profile <p> allow-version ...` 临时豁免，或等新版本。

## 功能

1. **侧边栏按钮**：向 sidebar 底部的 `sidebar.footer.action` list slot 注入按钮。宽栏为「图标 + 文字」整行，窄栏（56px rail）为圆形图标；重启进行中图标持续旋转、文字带跳动点；失败时停止并显示原因。
2. **`restart_harness` 工具**：模型/agent 可直接调用（可选 `delayMs` 覆盖延迟）。
3. **令牌保护的 HTTP 路由**：`GET /api/restart-harness` 返回当前令牌（同源、限 loopback），`POST /api/restart-harness` 校验 `x-restart-token` 后触发重启。
   - 客户端**不再依赖页面注入**：桌面端窗口的 index 来自应用包内的静态 `dist`，宿主渲染时注入的 `globalThis.__DSH_RESTART_TOKEN__` 到不了那个页面，所以按钮改为先从同源 `GET` 取令牌再 `POST`。注入仍在（Web 端作为一次往返的快路径），页面已有令牌时不再请求。
   - 这条 `exact` 路由会**优先于** Connection 包的 `/api` 前缀路由，因此宿主通用 API 信任栅栏（loopback Host 校验 + 拒绝 `sec-fetch-site: cross-site`）不会作用到它——插件在 handler 内自行做了同样的校验，非 loopback / 跨站请求直接 403。

## 工作原理

Node/Electron 进程无法自己拉起自己，所以重启动作交给一个**独立进程组**里的 watchdog：

- `detached: true` → 子进程自成一个会话，父进程退出不会连带杀死它；
- `stdio: 'ignore'` + `child.unref()` → 不持有父进程的管道与事件循环；
- watchdog 本身只做三件事，**不依赖任何 Harness 服务**。
- 并发触发受跨进程单飞锁保护，进行中的重启不会被打断。

两种运行面的退出策略不同：

- **桌面端**（`process.connected`）：宿主**不自行退出**。Electron main 会把「非请求性的宿主死亡」当致命错误弹恢复对话框，而 dispose 完成的宿主又会因父 IPC 挂着事件循环不自然退出。所以由 watchdog 优雅退出**整个应用**（macOS：AppleScript quit 事件；Windows：`taskkill /IM` 发送 WM_CLOSE）、等它真正消失（滞留则升格强杀）后重新拉起。
- **web / headless**：HTTP 响应冲刷完毕后经 `ctx.appExit(0)` 有界退出，另有硬退出兜底。

进程匹配方式（watchdog 用它判断「应用退干净了没」「拉起来没有」）：

- **macOS**：按完整路径模式 `<appName>.app/Contents/MacOS/<appName>`（pgrep -f），发信号前用 `ps` 复核 PID 归属。
- **Windows**：按镜像名 `<exe 文件名>`（tasklist）。`tasklist`/`taskkill` 输出按 CSV 结构解析，不依赖控制台代码页；每个 PID 强杀前都重新用 `tasklist /FI "PID eq"` 复核镜像名，防 PID 复用误杀。

## 配置

在 profile 的 `cordis.patch.yml` 里按 `id` 覆盖：

```yaml
- id: one-click-restart
  name: "@dsh-restart/one-click-restart"
  config:
    appName: "DeepSeek Harness"   # macOS: 应用名/进程匹配前缀;Windows: 兜底镜像名 <appName>.exe
    relaunchDelayMs: 1500          # 退出后到拉起之间的延迟
    maxRelaunchAttempts: 10        # 拉起重试次数
    # quitGraceMs 由 watchdog --quit-grace-ms 控制,最小 500;触发进行中的重复重启会被单飞锁忽略
    requestGracefulExit: true      # web 路径是否走 appExit
    enableHttpRoute: true          # 是否暴露按钮用的 HTTP 路由
    # restartToken: 固定令牌（默认每次启动随机生成）
    # appBundlePath:
    #   macOS:    /Applications/DeepSeek Harness.app
    #             macOS 桌面端默认由宿主 execPath 自动推导(.app 包路径),通常无需设置;
    #             headless(dsh web)无法推导时按提示设置这一项。
    #   Windows:  C:\...\DeepSeek Harness.exe（或其安装文件夹）
    #            Windows 桌面端默认自动使用当前运行的应用 exe,通常无需设置;
    #            headless(dsh web)拉起失败时按提示设置这一项。
```

## 故障排查

| 现象 | 原因与处理 |
|---|---|
| **侧边栏没有按钮** | 装完没重启 DSH；或 profile 的 `cordis.patch.yml` 里该行被 `disabled: true`；或 DSH 版本不兼容（见上）。先确认 `dsh.profile.bundles` 里有 `@dsh-restart/one-click-restart`。 |
| **提示 `failed to import`** | 装到的是没有 `lib/` 的源码。`lib/` 已随仓库提交，若仍发生，检查 `node_modules/@dsh-restart/one-click-restart/lib/index.js` 是否存在。 |
| **按钮变红「重启失败：unauthorized: restart token is stale」** | 页面持有的令牌与宿主当前令牌不一致（宿主重启后）。再点一次即可——按钮会自动丢弃陈旧令牌并重新取。 |
| **按钮变红「无法连接宿主，重启未开始」** | 取令牌的同源 `GET` 都没成功：宿主进程已不在、端口不通、或路由被禁用（`enableHttpRoute: false`）。确认 DSH 正在运行，或检查 profile 配置。 |
| **按钮变红「重启失败：forbidden」** | 请求不是从本机 loopback 同源页面发出的（被反代/远程访问改写了 Host，或 `sec-fetch-site: cross-site`）。此路由按设计只服务本机页面。 |
| **点了只退出、不重新拉起** | 看 `~/Library/Logs/DeepSeek Harness/crash-*.log`。若出现宿主被弹恢复对话框，说明走了非预期路径；macOS 上还需确认 `open -a "DeepSeek Harness"` 能拉起应用（应用名改了需同步 `appName`）。 |
| **Windows：日志出现 "cannot determine what to relaunch on Windows"** | watchdog 找不到要拉起的 exe（常见于 headless）。在配置里把 `appBundlePath` 设为应用 exe 的完整路径（如 `C:\Program Files\DeepSeek Harness\DeepSeek Harness.exe`），或确认应用装在 `%LOCALAPPDATA%\Programs\<appName>\`、Program Files 或注册表 `App Paths` 能找到的位置。 |
| **Windows：报 `--app-path` 指向 .lnk 被拒绝** | 快捷方式拿不到真实镜像名，退出阶段无法可靠判断「退干净没」。请直接指向 exe；指向安装文件夹也可以（会解析其中的 `<文件夹名>.exe`）。 |
| **Windows：管理员权限运行的 DSH 重启失败** | watchdog 继承宿主的令牌；若应用以管理员运行而拉起被 UAC 拦截，请以相同权限层级运行，或检查组策略。 |
| **点了完全没反应** | 应用可能有活跃任务，Harness 自身的退出确认拦下了。 |

## 从源码构建

```sh
pnpm install
pnpm build          # tsc 产出 lib/index.js 与 lib/index.d.ts，esbuild 产出 lib/client.js
```

> 自 v0.1.4 起 `src/index.ts`（宿主半部）与 `lib/` 产物重新同步：`pnpm build` 先跑 `tsc -p tsconfig.build.json` 产出 `lib/index.js` + `lib/index.d.ts`，再跑 `scripts/build-client.mjs` 产出 `lib/client.js`。改宿主半部请改 `src/index.ts` 后重新构建并提交 `lib/`。

`lib/client.js` 是发往浏览器的 closure-factory 产物（`window.__ModuleLoader__.load({ id, factory })`），只外部化 `react` / `react/jsx-runtime` 两个宿主种子模块。**改动 `src/` 后请一并提交 `lib/`**，否则 `github:` 安装拿到的仍是旧代码。

## 目录结构

```
├── package.json          # dsh.bundle（host patch）+ dsh.client（web 声明）+ exports["./client"]
├── cordis.patch.yml      # 贡献给 profile 的 patch layer
├── src/index.ts          # 宿主半部源码（与 lib/ 产物同步）
├── src/client/index.tsx  # 客户端半部：侧边栏按钮
├── scripts/relaunch.mjs  # 独立 watchdog
├── scripts/build-client.mjs
└── lib/                  # 预构建产物（随仓库提交）
```

## 许可

[MIT](./LICENSE)

## 变更记录

详见 [CHANGELOG.md](./CHANGELOG.md)。
