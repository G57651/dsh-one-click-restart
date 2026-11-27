# dsh-one-click-restart 变更记录

### 0.3.2

真机回归发现的并发修复:

- **宿主侧重启冷却期(10 秒)**:watchdog 的单飞锁只拦"并发"的 watchdog——若第二次触发来得晚、其 watchdog 在第一次重启**完成之后**才完成启动,它会拿到已释放的锁,把刚拉起的应用再重启一遍(真机双触发实测复现)。现在同一宿主进程 10 秒内的重复触发直接忽略,返回 `watchdogSpawned: false` 与说明。

### 0.3.1

代码审查修复轮(由 GLM 5.3 Flash 按任务书执行、独立门禁验收、人工二次审查):

- **watchdog 跨进程单飞锁**:并发触发的重复重启不再互相干扰——锁文件(`%TEMP%\dsh-one-click-restart.watchdog.lock`,内容为持有者 PID)保证同一时刻只有一个 watchdog 执行退出/拉起;持有者存活时后来者立即避让(实测 87ms 退出),持有者死亡时陈旧锁被接管,所有退出路径均释放锁。修复"重启进行中再点一次会把刚拉起的实例再杀一遍"的竞态。
- **路由退出判定统一**:HTTP 路由的延迟退出分支改用与 `performRestart` 相同的 `exitOwnedByWatchdog()`(= `isDesktopHost() || isWindowsAppHosted()`),forked 宿主形态下不再误走 web 自退出路径与 watchdog 竞争。
- **补齐类型声明**:`lib/index.d.ts` 补 `isWindowsAppHosted`(运行时已导出而类型缺失)。
- **参数处理**:`--delay 0` 合法(原被静默改为 1500);`--quit-grace-ms` 低于 500 时显式告警后再取默认值。
- **解析加固**:`winAppPids` 把 tasklist 非零退出且无结构化输出视为"未知"而非"无进程"(防误判应用已退出);注册表 `App Paths` 值改按 `REG_SZ` 列头定位(路径值含 `_SZ` 时不再截断);`--app-path` 拒绝 `%` 与 `!`(会被 `cmd /c start` 展开)。
- **README**:补单飞锁与 `quitGraceMs` 说明。

### 0.3.0

**macOS 重启提速：watchdog 自身耗时中位数 1754ms → 851ms（Calculator.app 实测，5/5 成功；同样 6/6 通过 bundle 路径模式）**

取消的三处等待，全部来自「无法更快确认状态」而非真实工作需要：

- **quit 事件不再串行等待回执**：`tell application X to quit` 的 AppleScript 回执要等应用**拆完**才返回（实测约 560ms），旧实现 `await` 它之后才开始轮询退出,等于把这段时间和退出等待串起来。现在发出事件后立刻并行轮询，回执只用于失败告警；`quitGraceMs` 到期强杀的兜底语义不变。
- **退出检测改为进程内 PID 存活轮询**：旧实现每 150ms `spawn` 一次 `pgrep`（每次约 23ms 进程开销）。现在先用 `pgrep` 抓一次 PID 集合，之后用 `process.kill(pid, 0)`（约 0.5µs，ESRCH=已死 / EPERM=仍活）以 **40ms** 粒度轮询；集合清空时再做一次 `pgrep` 全扫，扫到即认领新 PID（退出过程中新生的 helper 也能被抓住）。PID 复用不会制造假活——只会多等一轮，最终仍由全扫裁决。
- **取消退出后固定 1 秒等待**：这段等待原本只为躲 LaunchServices「进程已死但注册还在」的竞态（此时 `open -a` 只会激活尸体、返回 0 却不拉起）。改用 `open -n` 强制新实例后该竞态不再成立，只剩 250ms 收尾沉降；`open -n` 仅在确认应用已消失后使用（否则会开出第二份实例）。
- **拉起目标改为 bundle 路径**：桌面宿主从自身 `execPath`（`<bundle>.app/Contents/MacOS/<exe>`）推导 `.app` 路径并作为 `--app-path` 传给 watchdog，`open` 因此跳过按应用名的 LaunchServices 查找；`appBundlePath` 配置仍优先。web/headless 路径不变（不传 `-n`，应用从未运行过）。
- **拉起验证轮询 200ms → 100ms**。

Windows 代码路径零改动（9 个 `win*` 函数逐字节比对一致）；`quitGraceMs`/`maxRelaunchAttempts`/argv 契约/日志格式均未变。

### 0.2.1

Windows 真机反馈的三项修复:

- **重启提速(~20s → 点击到窗口恢复约 7.5s)**:Windows 上 `taskkill /IM` 的 WM_CLOSE 对托盘常驻应用(无窗口可收)完全无效,原实现仍傻等 15 秒宽限才强杀。现在 Windows 默认宽限 **1 秒**(`--quit-grace-ms`,macOS 仍为 15 秒):WM_CLOSE 要么一秒内生效、要么根本不会生效;desktop 退出模式下触发响应冲刷所需的延迟封顶 200ms(原为完整 `relaunchDelayMs` 1.5s);强杀阶段对全部 PID **并行**复核与终止(原为逐个串行);所有轮询间隔 150ms。退出阶段(点击→进程组替换)实测约 3.4s,其余约 4s 为应用自身启动,插件无法压缩。
- **重启后不再缩在托盘**:改为经 `cmd /c start` 拉起——与用户双击完全同构的进程形态(正常 STARTUPINFO 显示状态、无 Electron 子进程上下文)。原先的裸 detached spawn 会以异常显示状态创建首窗口,应用"隐形"启动只剩托盘图标。拉起环境剥离 `ELECTRON_*` / `CHROME_*` 继承变量(含指向已死父进程的 crashpad 管道)。
- **修复宿主形态判定**(真机发现):Windows 桌面宿主有两种形态——Electron utilityProcess 子进程和 fork 出的 node 模式子进程——哪种形态出现**随启动而异**,原实现依赖的 `process.connected` 在 forked 形态下为 false,导致重启什么都不发生(不传 `--app-path`、不退出)。现在:只要 `process.execPath` 不是裸 node.exe 就传 `--app-path`;desktop 判定增加"父进程镜像名 == 应用 exe"检查(`isWindowsAppHosted`,apply 后首次使用时计算一次),两种形态都正确走 quitApp 路径。

### 0.2.0

**Windows 平台适配**（watchdog 与宿主半部；macOS 行为零变化）：

- **`scripts/relaunch.mjs` 全面跨平台化**，按 `process.platform` 分派,macOS 路径（AppleScript quit / pgrep / ps / `open -a`）原样保留,新增 Windows 实现：
  - **优雅退出**：`taskkill /IM <镜像名>`（不带 `/F`）向应用窗口发送 WM_CLOSE——正常关闭路径,Electron main 走自己的 quit 流程（AppleScript quit 事件的对应物）。无窗口进程（包括 watchdog 自身）会被该命令拒绝而非强杀,因此它伤不到 watchdog。
  - **强杀升级**：宽限期后逐 PID 复核镜像名（`tasklist /FI "PID eq"`,防 PID 复用误杀）再 `taskkill /F /PID`。**从不用 `taskkill /IM /F` / `/T`**。
  - **同镜像自排除**（Windows 特有关键点）：Windows 上 Electron 的 utility process 与主进程是同一个 exe,watchdog 由 `process.execPath` 在 `ELECTRON_RUN_AS_NODE` 下拉起——与应用**共享镜像名**。所有 tasklist 枚举都排除 watchdog 自身 PID,否则「应用退干净了」永远不成立、升级阶段会杀死 watchdog 自己。
  - **重新拉起**：直接 detached spawn 应用 exe（`windowsHide`,`cwd` 设为 exe 目录,剥离 `ELECTRON_RUN_AS_NODE`）。目标解析顺序：`--app-path`（exe 或安装文件夹,拒绝 .lnk）→ `%LOCALAPPDATA%\Programs\<appName>\` 与 Program Files 的 `<appName>.exe` → 注册表 `App Paths`。解析失败立即退出并提示设置 `appBundlePath`,不空耗重试次数。
  - tasklist/taskkill/reg 输出按 CSV 结构解析,不依赖控制台代码页;新增 `--quit-grace-ms` 参数（默认 15000）。
  - `--app-name` 校验补充拒绝反斜杠与冒号（Windows 路径注入面）;`--app-path` 新增绝对路径与引号/控制字符校验。
- **`src/index.ts` 宿主半部**：`spawnWatchdog` 在 Windows 桌面端默认把 `process.execPath`（即应用 exe）作为 `--app-path` 传给 watchdog——桌面端零配置可用;headless 不传（execPath 是 node.exe,拉起它是错的,走上面的解析链）。spawn 增加 `windowsHide: true`,避免 watchdog 闪控制台窗口。工具描述与配置 schema 说明同步。
- **验证**（Windows 11,以真实进程完成,测试脚本用后即弃）：
  1. 完整桌面链路:带窗口的测试应用经 WM_CLOSE 优雅退出（以 `FormClosing` 落盘文件证明非强杀）→ 重新拉起为新 PID,watchdog 退出码 0;镜像名含空格的引号处理正确。
  2. 同镜像自排除:watchdog 与目标同镜像时,tasklist 枚举出 2 个 PID,排除自身后恰为目标。
  3. 免配置解析:exe 置于 `%LOCALAPPDATA%\Programs\Fake Test App\` 时仅凭 `--app-name` 完成解析与拉起。
  4. 不可解析目标 98ms 快速失败,提示设置 `appBundlePath`。
  5. 无窗口应用拒绝 WM_CLOSE → 宽限期后按 PID 强杀 → 拉起成功。
- `lib/` 产物同步。Linux 不在本次范围（README 平台表已注明其自动化拉起仍不可用）。

### 0.1.6

适配 DSH 0.2.1-rc.3（插件行为零变化，仅清单声明与依赖对齐）：

- **`engines.dsh` 补上 `^0.2.1-rc.3`**：范围变为 `^0.2.0-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3`。
- **`@deepseek-ai/dsh-tools` peer 范围同步补上 `^0.2.1-rc.3`**：原范围以 `^0.2.1-rc.2` 结尾，按 semver 默认语义不匹配 rc.3，显式补齐消除歧义。
- **devDependencies 全部对齐 0.2.1-rc.3**：`dsh-client-ui-renderer` / `dsh-client-ui-slots` / `dsh-cmdline` / `dsh-host-webserver` / `dsh-tools` 从 0.2.1-rc.2 升到 0.2.1-rc.3。
- **验证**：`tsc -p tsconfig.build.json` 与 `tsc --noEmit` 通过；`scripts/build-client.mjs` 产出客户端 bundle（外壳与 sourcemap 行偏移修复保持不变）；按宿主真实判定逻辑对 0.2.1-rc.3 / rc.2 / 0.2.0-rc.1 三版本判定全 PASS。

### 0.1.5

- **适配 DSH 0.2.1-rc.2**：devDependencies 全部对齐 0.2.1-rc.2（`@deepseek-ai/cordis` 4.0.5、`dsh-client-ui-renderer` / `dsh-client-ui-slots` / `dsh-cmdline` / `dsh-host-webserver` / `dsh-tools` 均升到 0.2.1-rc.2）。
- **补 `engines.dsh`**：新增 `^0.2.0-rc.1 || ^0.2.1-rc.2`，让宿主在安装前就能判定兼容，而不是仅靠 peer 预检。`@deepseek-ai/dsh-tools` peer 范围同步补上 `^0.2.1-rc.2`——只写 `^0.2.0-rc.1` 时，按 semver 默认语义（不带 `includePrerelease`）判定为**不满足** 0.2.1-rc.2，会让 `pnpm` 等工具报 peer 冲突。
- **修复 Windows 构建脚本**（真实缺陷，两处）：
  - `outputFiles` 的键此前用 `file.path.split('/').pop()` 取文件名——esbuild 在 Windows 上返回反斜杠路径，切分后键是整条路径，`outputs['client.js']` 为 `undefined`，Windows 上构建直接崩。改用 `node:path` 的 `basename()`。
  - `body.padStart(before.length, '\n')` 是**静默无效**的：`padStart` 按总长度补齐，而 bundle body 远长于 6 字符，所以一行都没补，sourcemap 相对 `lib/client.js` 整体偏移 6 行（断点与错误堆栈全部指错位置）。改为 `shiftMap()` 在 map 的 `mappings` 前面补 6 个分号，按行偏移映射；已对照 esbuild 原生 map 验证：行数差正好 6、去掉 6 个前导分号后 `mappings` 与原生逐字符一致。

### 0.1.4

- **修复客户端 bundle 无法加载**（隔离 DSH 0.2.0-rc.2 真机测试发现）：`lib/client.js` 包装行的 `{ value: Module }` 缺少引号——`Module` 在 factory 作用域未定义，浏览器加载客户端入口即抛 `ReferenceError: Module is not defined`，**侧边栏按钮因此从未出现**（宿主报 "web boot: 1 entry did not activate"）。本版把 `src/index.ts` 同步到 lib 的最新实现并重新执行 `pnpm build`，由 `scripts/build-client.mjs` 的正确包装模板产出客户端产物，从构建链上根治。
- **`src/index.ts` 与 `lib/` 重新同步**：此前 src 停留在 0.1.1 语义（无 volatile 配置、无 GET 令牌分支、无回环信任栅栏、仍是旧服务名 `restartHarnessToken`），而 lib 是权威产物。现在 src 是完整的 TS 源（`Volatile` 配置接口、`configValue`/`readConfig` 快照、GET+POST 路由、`isTrustedLoopbackRequest`、裸 IPv6 `::1` Host 修正、`oneClickRestart.token` 命名空间化 provide），`pnpm build`（tsc + esbuild）产出全部 lib/ 产物，类型检查通过，行为经 10 项回归断言验证与 0.1.3 逐项一致。

### 0.1.3（重构版，对外行为与接口不变）

- **`lib/index.d.ts` 与实现对齐**：删除了实现里既未导出也不存在的 `configValue` / `resolveConfig` 导出声明（二者在 `lib/index.js` 中是模块内私有函数）；补上已导出的 `isTrustedLoopbackRequest` 类型声明。此前从类型入口 import 这两个名字会得到运行时 `undefined`。
- **`apply()` 拆分**：工具定义与 HTTP route handler 分别提取为 `createRestartTool` / `createRestartRouteHandler` 工厂（模块内私有），`apply` 只负责装配。GET 返回 apply 期令牌、POST 按快照令牌校验、web 路径经 `finish`/`close` 延迟退出等行为逐行保留。
- 工具名、路由、配置字段、令牌缓存与信任栅栏逻辑零变化；watchdog（`scripts/relaunch.mjs`）与客户端产物（`lib/client.js`）未改动。

### 0.2.0-rc.1（未发版，工作树）

针对 DSH 0.2.0-rc.1 的一轮修复：

- **修掉「按钮 401 unauthorized」根因**：桌面窗口的 index 由应用包内静态 `dist` 提供，宿主 `webserver/index-inject` 的注入行到不了那个页面，`globalThis.__DSH_RESTART_TOKEN__` 恒为 `undefined`。改为客户端先同源 `GET /api/restart-harness` 取令牌再 `POST`；注入保留为 Web 端快路径。`lib/index.js` 的 handler 增加 GET 分支（`{ token }`，`cache-control: no-store`），`Allow` 改为 `GET, POST`。
- **补上被 exact 路由绕过的信任栅栏**：该路由优先于 Connection 包的 `/api` 前缀路由，所以通用栅栏失效；handler 内新增 loopback Host 校验与 `sec-fetch-site: cross-site` 拒绝（不通过 → 403）。
- **客户端不再把网络错误当成功**：取令牌失败时返回失败并给出可操作文案（原来一律 `{ ok: true }`）；只有「已持有令牌、POST 确已发出」后的连接中断才按成功处理。
- **配置字段全部 `.volatile()`**：7 个字段改为 schemastery volatile 引用，读取统一走新的 `configValue` / `readConfig` 快照，HMR 重载后令牌与设置不会钉死在旧值上。
- **服务名命名空间化**：`ctx.provide('restartHarnessToken')` → `'oneClickRestart.token'`（`lib/index.d.ts` 的 module augmentation 同步）。
- **`dsh.client.inject` 补 `@deepseek-ai/dsh-client-ui-renderer`**（`slots` 服务的真实提供者；sidebar 保留）。
- **devDependencies 对齐 0.2.0-rc.1**（原来是 0.1.7-rc.x）。
- **watchdog 加固**：`--app-name` 增加白名单校验（非法值回退默认名并告警）；`killRemaining` 改为先 pgrep 枚举 PID、`ps` 复核归属后再按 PID 发信号，并打印被杀 PID，不再用 `pkill -f` 直接匹配全命令行。

### 0.1.1

- **package.json**：`@deepseek-ai/dsh-tools` peer 范围放宽为 `^0.1.7-rc.1 || ^0.2.0-rc.1`——0.2.0-rc.1 起宿主对 `@deepseek-ai/dsh-*` 命名空间的 peerDependencies 做兼容性预检，旧范围在 0.2.0-rc.1 上会被预检禁用（stderr 报 "disabling profile plugin"）。`tools` 服务名、`defineTool`、`webServer.register(WebRoute)`、`webserver/index-inject` 的 `{kind:'global'}` 行、`ctx.get('appExit')` 在 0.2.0-rc.1 均未变化，此改动仅为通过预检，宿主侧代码零改动。
