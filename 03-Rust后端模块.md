# 03 · Rust 后端模块详解

模块按域分组（✗ 本页不写模块总数：它随分支漂移，要数就现数 `main.rs` 的 `mod` 声明）；
局域网控制另成一支模块树（`lan_control/` 10 文件，as-of 主仓 `a725944`），列在音频域之后。

> ⚠ 局域网控制一节是**新批次口径**（行数与符号名 as-of 主仓 `a725944`），与下面两段旧批次的
> 快照基线不同，勿混用。`commands.rs` 的条数与行数仍属旧批次：五枚 LAN 主机命令已加在该文件，
> 清单见 [05 §1](05-命令与事件参考)。

> ⚠ **本页有两批行数口径，勿混用**：
> - 旧批次 as-of 主仓 `8a42d8d`（2026-09-20），下文 24 个模块的**行数与内联行号仍是该快照**。
>   按 Wiki 规范「重构导致的行号漂移 → 惰性处理」，本次**不追改**，检索以符号名为准。
> - **新增批次 as-of 主仓 `ccdc445`（2026-09-26）**：补录 6 个此前漏记的模块
>   （`taskbar_widget` / `device_identity` / `battery_notify` / `bt_ble` / `toast` / `xinput`），
>   它们的行数是该快照的实测值。
>
> 漏记的代价是真实的：任务栏信息窗（`taskbar_widget.rs`）与物理设备身份（`device_identity.rs`）
> 曾长期在本页**完全不存在**，两者的详解分别见 [15-任务栏内嵌与自绘](15-任务栏内嵌与自绘) 与
> [16-物理设备身份](16-物理设备身份)。

> **行数 as-of 主仓 `8a42d8d`（2026-09-20）**，该批次全量重 derive。
> ⚠ 旧值（页面自称「2026-09-09 快照」）**不是任何单一时刻的快照**：25 个可比行数里，
> 只有 **12** 个能在 `4e91532`（2026-08-31，「拆分 windows/audio 大模块」那次）精确复现，
> 其余相对该提交偏差 **−36 ~ +100** 行（有早有晚）⇒ 页面上的数字是**跨多个时间点手工累计**的，
> 「2026-09-09 快照」这一声明本身不成立（`2026-09-10` 的 `ee99ad5` 处吻合 **0/25**）。
> 本次 24 处模块行数 + 3 处子文件行数 + 13 处内联行号一律按上述 as-of 实测重写。

## 窗口域

### main.rs（1191 行）— 入口与看门狗

- `install_panic_hook()`：panic 落盘 `[panic]` 日志 + MessageBox 再退出；payload 与 location 双提取
- `wait_process_exit()`：OpenProcess + WaitForSingleObject 内核级等待，看门狗重启专用
- `watchdog_self_restart()`（`main.rs::watchdog_self_restart`）：spawn 自身 `--autostart --watchdog-restart=<pid>` 后 exit(0)
- setup 装配已拆为命名函数（纯搬移行为零变化）：`forward_second_instance`（单实例转发）/ `spawn_dev_open_settings`（调试自动开窗）/ `spawn_startup_update_check`（启动更新检测+Toast）/ `spawn_watchdog`（看门狗线程）/ `handle_window_event`（窗口事件）
- 启动时序、命令注册表——详见 [02 §2](02-架构总览)
- `#![warn(unused_imports, dead_code)]` 全局 lint，pre-commit 强制零警告

### popup.rs（383 行）— 弹出面板生命周期

- `cubic_bezier`（popup.rs:20）：Win11 风格缓动曲线的牛顿迭代求解器
- `compute_position`（popup.rs:48）：托盘坐标 → 目标位置（tray_y - POPUP_H - 15）与屏外起点
- 三个入口 `toggle / open_popup / close_popup` 均有 ANIMATING 门禁；`close_popup` 额外 is_visible 防护使其可被失焦事件安全重复分发
- `show()`（popup.rs:193）：**resume_webview → 屏外定位 → 置顶 → show → place_below_taskbar** 的固定顺序——顺序即不变式，勿重排（教训见 [07 §3](07-踩坑复盘-高频回归)）
- `animate_close` 末尾 `suspend_webview`：渲染进程休眠既是内存优化也是 B 类假死根治的一半
- `create()`：恒透明出生（`transparent(true)` 无条件）；圆角 DWMWA_WINDOW_CORNER_PREFERENCE=33

### windows.rs（773 行）— 窗口定位/层级/通知基础设施

| 区块 | 内容 |
|------|------|
| `browser_args()` | WebView2 附加参数：renderer-process-limit=1 等；硬件加速关闭时追加 --disable-gpu 族 |
| `open_settings_inner` | 已有窗口重开路径整体 spawn 化；新建走 async_runtime；两路径均恒透明出生 |
| `monitor_*` / `resolve_work_area` / `clamp_window_to_work_area` | 显示器定位/工作区换算/跨 DPI 钳制 |
| `system_dark_mode()` | 读注册表 `AppsUseLightTheme` |
| `place_below_taskbar()` | FindWindowW("Shell_TrayWnd") + SetWindowPos 插队到任务栏正下方（topmost 波段内）；Explorer 重启间隙找不到任务栏则保持原序 |
| `resolve_toast_icon` / `build_toast` / `AUMID` | Toast 图标解析 + 通知装配；AUMID 常量已被 battery_notify/main 复用 |
| `register_aumid` | 开始菜单快捷方式写入 AUMID，使 Windows 通知显示应用图标 |

> 原 windows.rs 的 DWM 材质与 WebView2 底层控制已于 4e91532 拆至
> window_material.rs / webview.rs（见下）。

### webview.rs（433 行）— WebView2 底层 COM 控制

- `set_webview_bg_color`：QI ICoreWebView2Controller2 vtable slot 16 SetDefaultBackgroundColor；`ensure_webview_bg_transparent` 带 4 次退避重试（恒透明架构关键）
- `suspend/resume_webview`：走 `webview2-com-sys` 类型安全 API（`controller.CoreWebView2()` → `cast::<ICoreWebView2_3>()` → `TrySuspend` / `Resume`），**不再手抄 IID、不再手写 vtable 偏移**；前置 `SetIsVisible(false)` 是 `TrySuspend` 的硬性前置条件。完成回调 `try_suspend_cb` 仍是**手写的最小 COM 对象**，但已实现**真实引用计数 + 契约合规的 QI**。✓ **引用计数约定**（2026-09-20 实测，WebView2 运行时 **137.0.3296.52**）：`create()` 置 1 归调用方；**成功路径运行时恰好 1×AddRef → Invoke → 1×Release**；**失败路径**（`IsVisible=TRUE` ⇒ 同步 `HRESULT_FROM_WIN32(ERROR_INVALID_STATE)`）运行时**零次引用操作** ⇒ 调用方**无论成败都只释放自己那一份**（`release_owned`），两条路径都恰好回收一次。⚠ 旧实现（`add_ref` 恒返回 1 + `release` 无条件回收）只在「Release 恰好一次」时正确，而 WebView2 是 **Evergreen**（运行时自动更新）⇒ 那种写法不构成保证。**改这段代码前先读 `webview.rs` 的 `try_suspend_cb` 模块头注释。**

### window_material.rs（305 行）— DWM 窗口材质

- 三层降级：DWMWA_SYSTEMBACKDROP_TYPE(38) → DWMWA_MICA_EFFECT(1029) → SetWindowCompositionAttribute BlurBehind（未公开 API，LoadLibrary 动态解析）
- `check_material_support` 用 RtlGetVersion 按 build 号判定（mica≥22000，acrylic≥17763）
- `set_window_material`：恒透明架构运行时切换协议——先 emit `material-changed` 让前端铺 CSS，再延迟 120ms 摘 DWM 背景板且执行前复核配置防快速往返竞态

### tray.rs（1121 行）— 托盘与后台监听

- `setup_tray`（tray.rs:436）：自启状态同步 → 构建音频子菜单 → 主菜单 → TrayIconBuilder 接线
- **菜单事件处理铁律实例**（tray.rs:463-465 注释）：show/volume/settings/about/audio_dev_ 分支全部 `std::thread::spawn` 移出事件线程
- 左键点击（tray.rs:556-589）：spawn 内做坐标换算（**物理坐标 x/y 都要除缩放系数**，双臂匹配）+ toggle
- `start_device_watcher`：10s 轮询设备缓存，diff 变化才 spawn 更新 tooltip
- `start_theme_watcher`（tray.rs:307）：RegNotifyChangeKeyValue + 事件等待，深浅色切换事件驱动刷新图标（四象限：深/浅 × devices/volume）
- `config-changed` / `tray-devices-changed` / `audio-devices-changed` 三个内部事件接线

### state.rs（847 行）— 全局状态

TRAY_POS / POPUP_POS / ANIMATING / AUTO_START / AUTO_MENU_ITEM / DEVICES_CACHE 六个全局 + `lock_unpoisoned` 统一毒化恢复句式。

> ✓ **锁序的单一来源在本文件的模块文档**（文件头），不在 Wiki：全局锁的层级、
> 允许的嵌套边白名单（当前仅 3 条）、禁止的反向边、自查命令全在那里。
> 详见 [13-架构决策与纪律](13-架构决策与纪律)。

### taskbar_widget.rs（9369 行）— 任务栏内嵌信息窗 ✓ 本仓最大模块

- 把设备状态窗**嵌入 Windows 任务栏内部**（popup → 改样式 → `SetParent` → 预乘 32bpp DIB
  自绘 + `UpdateLayeredWindow`），非顶层覆盖窗。
- 含拖拽定位、Z 序幂等重申、50ms 光标轮询驱动的 hover、`WM_MOUSEWHEEL` 滚轮调音量
  （触发区复用 tooltip 的 `item_rects`；写音量在**单后台线程 + 通道**里串行做，
  写完**乐观更新快照并立即重绘**，不等下一轮 WMI 枚举）。
- ⚠ **本页只给定位**；平台硬约束（可见四条件、`supportedOS`、Z 序、命中测试、两条 DPI 口径）、
  验收方法论与已退役的避让方案，**全部见 [15-任务栏内嵌与自绘](15-任务栏内嵌与自绘)**。
- 消费方是 [16-物理设备身份](16-物理设备身份) 提供的 `PhysicalDevice` 聚合。

### taskbar_tooltip.rs（1579 行）— 任务栏 hover 提示窗 ✓

- 每设备独立 hover 提示的**自绘分层窗**（不走 Windows 原生 tooltip）。
- ⚠ 提示窗的**矩形来源必须与 widget 绘制同源**（`item_rect_on_screen` 走同一份
  `LAST_ITEM_RECTS`）；另算一份就是第二个布局来源，**分叉后不报错、只是挂错设备**。
- 平台约束与验收口径同 [15 章](15-任务栏内嵌与自绘)。

### taskbar_music.rs（1187 行）— 音乐控制组件的数据层 ✓

- SMTC（`GlobalSystemMediaTransportControlsSessionManager`）封装：**单后台线程 +
  MTA**，所有 `TryXxxAsync` 全部 `join()`；回调只单向投递、**绝不反等 UI**。
- ✗ 循环退出条件**只能**是「通道断开」，否则实测约 90 秒后订阅被 drop、快照被
  清空 ⇒ 面板按回落链退成设备组，而**日志里看不出任何异常**。
- 快照 `MusicSnapshot`：会话列表 / 当前下标 / 封面缓存键 / 记住的会话 id /
  **会话音量与 pid**（由 ≤1.5s 轮询按 AUMID↔exe 匹配带回）。
- ✓ **SMTC 只给 AUMID、不给 PID**：音量与「点封面激活窗口」都靠
  [`audio.rs`](#) 的匹配口径架桥（`find_media_sessions`）。
- 平台约束、封面与三键的布局口径、`windows` crate 0.62 的 SMTC 坑 ⇒
  **见 [15 章 §10](15-任务栏内嵌与自绘)**。

### taskbar_layout.rs（633 行）— 任务栏占用区探针（「自动」位置）

- 给 `taskbar_position = "auto"` 供数据：问 **UI Automation** 要交互元素的
  **包围盒**（开始 / 已固定应用 / 运行中任务按钮 / 托盘 / 时钟），再求一个放得下
  窗口的真实空隙。✗ 与已退役的「逐列扫像素找空白段」**不是同一件事**
  ⇒ 判据、两个必踩的坑与真机验收全部见 [15 章 §10.13](15-任务栏内嵌与自绘)。
- ✗ **只在后台线程跑 + 结果缓存**：UIA 是跨进程调用，提供方卡死时不会自己返回
  ⇒ 主线程只做一次纯内存读，读不到就退回整条任务栏（= 今天的行为）。
- ✗ **任何不确定都退回**：探针失败 / 超时 / 元素数为 0 / 枚举被截断（>512）
  ⇒ `reliable = false`。依据：UIA 返回 0 个元素**不能**证明任务栏是空的。
- ✗ **两个必踩的坑**（本机实测：不处理就**永远不生效**）：① UIA 会连**容器**
  一起返回（实测抓到 `789..2124`、`2085..2560`）⇒ 必须做「只留最内层」过滤；
  ② widget 自己是任务栏的**子窗口** ⇒ 必须按 pid 排除，否则窗口会躲自己。

### media_activate.rs（274 行）— 点封面激活对应应用

- 把 SMTC 会话的 **AUMID** 翻译成「前台窗口」：**三段递进**（可见窗口 →
  按 exe 拉起 → `shell:AppsFolder`），详见 [15 章 §10.12](15-任务栏内嵌与自绘)。
- ✗ 全程只做 Win32 快调用，**不做 COM 枚举、不持锁** —— 它跑在**窗口线程的点击
  路径**上，一次音频会话枚举（实测百毫秒级）就会让 widget 卡顿 ⇒ pid 由音乐
  后台线程预先算好放进快照。
- ⚠ **已知缺口**：托盘气泡无法通用触发（`Shell_NotifyIconGetRect` 所需的 id 由
  应用自己注册、第三方查不到）。

### toast.rs（122 行）— 系统通知

Windows 通知气泡的轻量封装，供「位置不可用」类需要用户知晓的状态使用。
⚠ `app.listen` 回调线程纪律对它的调用方同样适用（见 AGENTS.md）。

## 设备域

### wmi_query.rs（527 行）— 设备查询管线主管道

- `query_devices(fresh)`（wmi_query.rs:61）：完整管线见 [02 §3.1](02-架构总览)；WMI 复用主线程 COM（assume_initialized）
- PNPCLASS 白名单常量：AudioEndpoint/Bluetooth/HIDClass/Keyboard/MEDIA/Mouse/Monitor
- `BT_STATUS_CONNECTED` 字符串常量供 WMI 构造与托盘判断共用，避免字面量散落
- 正则编译缓存（OnceLock），避免每次查询重复编译
- 列表构建后经 `fill_24g_battery` 从 wireless_24g 缓存填充接收器电量（恒启用，无开关；fresh=true 强制现查）

### bluetooth.rs（958 行）— 蓝牙连接管理

- `bt_action(device_id, action, is_ble)`（bluetooth.rs:393）：连接/断开统一入口；纯 Rust 实现（曾为 C#/PowerShell 方案，1286b22 重写）
- 蓝牙操作全局锁防并发干扰适配器状态；RAII 包装 HANDLE/COM 对象
- `find_paired_bluetooth_devices`：WinRT DeviceInformation 枚举配对设备；BLE 设备经 GATT Battery Service 读电量
- 电量双通道：BLE 走 GATT Battery Service（0x180F/0x2A19）；经典蓝牙（BTC）走 SetupDi 设备属性 `DEVPKEY_Device_BatteryLevel`（内联 FFI，`read_btc_battery_from_device_id`）。两通道按 `BtKind` 分派，SWR 缓存（成功 5 分钟 / 失败负缓存 60 秒）
- `check_device_connection`：用 core_name 比较（勿用原始名直接比较，2e4185e 教训）

### a2dp_sink.rs（1169 行）— 蓝牙音频接收（A2DP Sink）

- WinRT `AudioPlaybackConnection`（Win10 2004+）把本机变为蓝牙音箱。单控制器线程（MTA）+ 单连接模型：进程内至多一条连接对象（其 `Start` 注册模块级 TraceLogging provider，二次注册直接 `__fastfail`，出处 AudioPlaybackConnector 实测），换设备先释放
- 连接对象复用纪律（BlueAudioSink 实测，违反形成 2~8s 一次的「拆-建」循环）：OpenAsync 非 Success / 稳定观察未达 Opened ⇒ **复用**退避重试；OpenAsync 超时被 Cancel、武装失败、StateChanged=Closed ⇒ 对象污染，重试必须重建
- 武装（StartAsync）仅首次创建时执行一次，重试不重复武装（避免与手机侧协商互相打断）；退避 [2,4,8,16,30]s、最多 3 次自动重试，超限转待机把发起权交还手机（不死循环重连）
- arm/open/稳定观察等待以 100ms 步进轮询辅助结果、间隙查打断：`Disconnect` 即时生效落 Idle 并拆连接；其余消息暂存 `pending_msgs` 由主循环按原序回灌（连接中换设备不丢请求），已打断时积压请求一并作废（用户最后动作优先）
- 链路判活走 SetupDi 枚举 A2DP SNK 捕获端点接口类（{E6327CAD-DCEC-4949-AE8A-991E976A79D2}，仅回报激活中的端点，出处 AudioPlaybackConnector）；端点实例 id 含 `BTHENUM\DEV_<MAC>` 即 LinkReady。快照带 `device_mac`（12 位十六进制小写，两种 BTHENUM id 形态按序提取）供前端免缓存匹配
- 支持性探测在 `init()` 主线程同步完成（`supported()` 判定方——控制器异步探测会让启动约 1s 内的连接请求误报「不支持」）；命令只投递 `A2DP_TX` 通道，同步零阻塞
- **音量能力边界**（Xiaomi 17 真机实测 2026-11-13 + 四源核对）：**手机音量归手机所有，PC 既显示不到也反向控制不到**。依据：① `AudioPlaybackConnection` 官方 API 面无任何音量成员（仅 DeviceId/State/Open/Start/TryCreateFromId/StateChanged/Close）；② 微软官方答疑（Learn Answers 3870891）只讨论手机→电脑方向，开关在手机开发者选项「停用绝对音量」；③ 第三方自研栈 btframework 的同类产品只做本地音量、全文不提 AVRCP；④ AVRCP 规范的 TG→CT VolumeChanged 通知 spec 上存在但无实现走通。⚠ 防再误判：把「AVRCP 标准行为」当默认实现——**协议规范存在 ≠ Windows 实现了它**，能力结论必须实测
- **本机控制面 = 渲染侧转发会话**：Windows 收到手机音频后在默认渲染端点建转发会话（音量页应用音量卡片可见，显示名形如「麦克风（<蓝牙名> A2DP SNK）」），滑块控制**本机播出响度**——这就是产品上唯一有意义的音量旋钮。任务栏已接入同一份会话：钉住的手机条目音量与滚轮都调它（匹配判据唯一实现点 `device_identity::relay_session_matches`，两条取数路径同一守卫，失败降级不拖垮取数；判据全文见 15 §9.6）。音量页「输入设备」列表枚举的是 `DEVICE_STATE_ACTIVE` 捕获端点，A2DP SNK 端点有流才激活、实测未出现在该列表（设备到达通知已装，刷新链路是否传导到输入列表待复测）

### classify.rs（179 行）— 设备分类

`classify_device(name, pnp_class, pnp_id, caption)`：按 VID/PID 查 device_data 判定 2.4G 并路由类型（mouse/keyboard→输入，audio→音频，other→其他）。

### dedup.rs（182 行）— 去重

- `core_name(n)`：取括号内核心名并剥离蓝牙协议后缀（Hands-Free/Stereo/LE/Audio 等）。**注意与 tray::simplify_device_name 语义不同——本函数剥后缀返回 String，两者勿互换**（dedup.rs 头部注释显式警告）
- `try_insert`：核心名 + 连接类型联合判重，cn_index 倒排索引加速

### device_data.rs（295 行）— 2.4G 识别注册表
识别注册表 = **驱动编译期内置身份**（Σ `BatteryDriver.identities()`）⊕ **用户自定义文件**（`data/wireless_24g_devices_user.json`，同键最高优先、mtime 热重载）。内置 `wireless_24g_devices.json` 已废除——驱动是其所收录设备的身份数据权威源，结构性消灭「驱动有/注册表无」的死行。合并逻辑为纯函数（单测直接验证优先级）；对外查询 API（is_wireless_24g/get_device_name/get_device_type）签名不变。

### device_identity.rs（2791 行）— 物理设备身份（ContainerId）✓

- 引入 `DeviceKey`（`Container` / `Instance` / `Name` 三级降级链）+ `PhysicalDevice` 聚合，
  把音频端点、PnP 设备、蓝牙三条采集路径**收敛到同一个 `resolve()`**，按容器分组。
- ⚠ **本页只给定位**；平台实测（容器 GUID 版本位 = 派生方式、占位容器黑名单、
  `BaseContainers` 反向索引、hidapi 路径映射、`CM_Get_Device_ID_ListW` 的三种静默失败）、
  身份键的三条铁律与「重命名 vs 身份键」，**全部见 [16-物理设备身份](16-物理设备身份)**。

### bt_ble.rs（285 行）— BLE GATT 电量读取引出

从 `bluetooth.rs` 拆出的 BLE GATT Battery Service（0x180F/0x2A19）访问层。
⚠ 与 `BT_LOCK → BLE_CONN` 是**锁序白名单里仅有的 3 条嵌套边之一**（见 `state.rs` 模块文档）。

### xinput.rs（165 行）— XInput 手柄路径

经典 `XInput*` 只按槽位（0..3）寻址，**不暴露设备路径或任何稳定身份** ⇒
接两个同型号手柄时电量必然同值。⚠ 这是 **API 能力边界，非漏传参数**——
遇到「同型号两台手柄电量相同」时先确认这一点，别去翻驱动参数。

### wireless_24g/（2774 行 / 15 文件，as-of `8a42d8d`；`ccdc445` 时为 3135 行）— 2.4G 接收器电量

- 三层结构：`mod.rs` 对外入口 + TTL 缓存 / `hid_link.rs` hidapi Feature Report 传输层 / `drivers/` 协议族驱动目录 / `persist.rs` 成功电量落盘
- 驱动拓展：`drivers/mod.rs` 定义 `BatteryDriver` trait（matches/read_battery/identities/device_name/display_override）与注册表 `DRIVERS`。**组织约定：品牌子目录 `drivers/<品牌>/`，内为 `<设备类型>.rs` 驱动文件**（如 razer/mouse.rs），品牌级共享协议原语放子目录 mod.rs；驱动经 `identities()` 声明设备身份供识别注册表消费——身份与协议参数同表单一登记点；新「品牌+类型」在顶层注册表追加一行即可
- razer/mod.rs（281 行）：跨类型共享的协议原语（组包/CRC/回显校验/刻度换算）+ 品牌级参数词汇表 + 共用查询流程 read_battery_level()
- razer/mouse.rs（251 行，64 个 PID）：Orochi/Atheris/Pro Click/Viper/DeathAdder/Basilisk/Naga/Cobra/Mamba/Lancehead 系列，参数照抄 razermouse_driver.c 两张开关表：txid 三代（0x1F/0x3F/0xFF）× 时序四档（400ms Atheris 类 / 60ms VIPER 族 / 31ms 新代 / 1ms 默认）；不对称特例如 Viper V3 Pro 有线 31ms·无线 60ms 已逐行注释
- razer/keyboard.rs（174 行，12 个 PID）：BlackWidow V3/V4 Mini HyperSpeed、BlackWidow V3 Pro、BlackWidow V4 TKL HS、DeathStalker V2 Pro(TKL)，dev_type=keyboard；参数照抄 razerkbd_driver.c：txid 含键盘无线特有 0x9F，时序两档（600us→1ms / 4900us→5ms），接口索引差异由集合试探覆盖
- 验证状态：Orochi V2（0x0094）经实机标定（原始值 35↔实际 13%），其余为同族协议移植未逐一实测；查询失败日志附响应前 16 字节 hex 供社区凭 debug.log 远程定位；单测覆盖 CRC/报文布局/刻度换算/PID 去重/参考行防回归
- HID 枚举排序「厂商集合(≥0xFF00) → 鼠标集合(0x0001/0x0002) → 其余」：Orochi V2 无厂商集合，控制报文由 MI_00 鼠标集合应答 Feature Report（真机实测）
- 缓存策略：成功值 TTL 5 分钟 + 失败负缓存 60 秒，后台线程惰性刷新（`REFRESHING` 单飞防并发）；手动刷新走同步强制路径，复用同一互斥避免并发访问同一 HID 设备；成功值批量收尾落盘 `data/24g_battery_cache.json`（仅成功值、损坏自愈），进程重启以「已过期」种子载入——SWR 延伸至跨重启，首启即显上次电量（修复「已刷新」toast 早于电量显示）

### logitech/（mod.rs + hidpp.rs）— 罗技接收器电量

- 传输模型与雷蛇不同：HID++ 走 **output report 写 + input report 超时读**（hidapi `write`/`read_timeout`），hid_link 为其暴露 `open_path_handle`
- 协议帧：`[rid=0x11][dev_idx][feat][(fn<<4)|sw_id][params]`；sw_id=`0x0C`（生态登记避开 OpenRGB/LGSTrayEx/Solaar/G HUB）
- 电量路径优先级照抄 Solaar 实机分布：BatteryStatus(0x1000) → BatteryVoltage(0x1001，13 标定点插值表转百分比，覆盖 G Pro Wireless/G502 LS/G903 等) → UnifiedBattery(0x1004 func1)
- 单下游简化：槽位 1..6 ping 扫描（兼唤醒），恰一台在线才读电量；≥2 台记日志返回失败
- 接收器识别范围启发（046D & PID∈C500-C5FF）照抄 Solaar 口径；display_override 将下游设备名经管线替换卡片名

#### 新设备接入参考索引

| 场景 | 首选参考 |
|------|----------|
| 罗技新设备电量路径 | Solaar `docs/devices/` 实机 dump + `hidpp20.py battery_functions` |
| 罗技协议行为/错误码 | Solaar `base.py/hidpp20.py`；logiops 作 C++ 对照实现 |
| Windows 收发坑 | Mouser `_parse` report-ID 自动、Solaar `hidapi_impl.py` 平台注释 |
| 罗技 PID 型号库 | libratbag `data/` 设备定义 |
| Rust 参考实现 | OpenLogi（openlogi-hidpp/openlogi-hid 子 crate） |
| 跨品牌方法论 | Rainbow132 抓包逆向指南 |

### device.rs（110 行）— 数据模型

`DevType` 枚举（Mouse/Keyboard/Audio/Display/Battery/Input/Other 等）与 `Device` 结构（name/status/battery/is_bluetooth/dt 等）。

## 音频域

### audio.rs（827 行）— Core Audio 设备枚举/音量/会话 API

- 数据结构：`AudioDevice` / `AudioSession`（含 pid、Arc<str> 图标 data URL）/ `VolumeChangeEvent` / `SessionDeviceNames`
- `with_enumerator`：IMMDeviceEnumerator RAII 获取模板
- 设备音量族：`set_device_volume / toggle_device_mute / set_device_mute / set_shutdown_volumes`
- 会话族：`enumerate_audio_sessions`（进程名优先 FileDescription 版本信息）、`set_session_volume/mute`
- `resolve_session_device_names`：策略↔枚举桥接——查询各 pid 的覆盖设备名（调用 audio_policy::get_session_device 后映射到系统友好名）
- 快捷键动作：adjust_default_volume_up/down/toggle_default_mute 经 keybd_event 发 VK_VOLUME_* 虚拟键（借系统原生行为）

### audio_policy.rs（293 行）— 音频策略接口（自 audio.rs 拆出）

- `set_default_device`/`set_default_device_raw`：**IPolicyConfig 未公开接口 vtable slot 13**（SetDefaultEndpoint），CoCreateInstance 手调，三 role 循环设置
- 应用级设备切换 `set_session_device`/`get_session_device`：SetPersistedDefaultAudioEndpoint/GetPersistedDefaultAudioEndpoint 未公开接口。deviceId 必须打包为设备接口路径 `\?\SWD#MMDEVAPI#<id>#<后缀>`——裸 id 会得到 0x80070057 静默失败（052d113 根因，详见 [07 §6](07-踩坑复盘-高频回归)）
- `CLSID_POLICY_CONFIG` / `IID_IUNKNOWN` 常量归一于此，经 audio.rs pub(crate) use 重导出供 audio_spatial 复用

### audio_notify.rs（701 行）— 音频事件推送

- `init_audio_notify`（audio_notify.rs:486）：专职 STA 线程 = COM 初始化 + 注册隐藏消息窗口 `AudioNotifyMsgWindow` + 消息泵；monitor 以 Box::leak 挂在 GWLP_USERDATA
- AudioMonitor：设备级 IAudioEndpointVolumeCallback + 会话级 IAudioSessionEvents 双回调；`sync_callbacks` 对账式注册（增删会话补齐）
- SetTimer 每 3s 重同步会话列表（兜底漏报的变化）
- 变化统一 emit `volume-changed`（携带 session_id/device_id 区分）

### audio_spatial.rs（493 行）— 空间音效

- 自 audio.rs 拆分（71d5317）：CPolicyConfigClient 未公开扩展接口
- 槽位偏移经 **PDB 符号推导 + 运行时布局双重验证**；PolicySpatialClient RAII 封装
- 写入策略（8e3982e/4a2bc8b 迭代产物）：布局自检从硬闸门降级为日志；读回校验带 200ms 延迟重试；读取失败走降级写入路径（fmt=null 直写 + 尽力读回）；仅接口缺失才提示跳转系统设置

## 局域网控制域

`src-tauri/src/lan_control/`（10 文件 / 14250 行，as-of 主仓 `a725944`）——在同机内嵌一个
axum HTTP + SSE 服务，把 popup 页的编译期内嵌副本投给**同子网**设备的浏览器，远端经白名单
命令回写本机。整个域只有 `mod.rs` 对外接线（`install` / `request_shutdown`），其余九个文件
互相引用不外泄。架构决策（为何 `include_str!`、为何 HTTP+SSE、为何正向清单）见
[13 §27](13-架构决策与纪律)，命令与事件面见 [05 §5](05-命令与事件参考)。
⚠ 本节行数只作规模提示，重测口径 = `wc -l src-tauri/src/lan_control/*.rs`。

### mod.rs（109 行）— 装配与退出腿

- `install(app)`：建事件总线槽 → 装本机监听 → 建 actor → 按持久化意图投递恢复，四步同批。
  关闭态也照样建 actor 与槽位（恢复只有「投递一次 apply」这一条路，为「配置没开启」另起分支
  会让此后在设置页里开不动服务）。✗ 不在这里同步绑端口或枚举网卡（`setup` 跑在主线程）。
- `request_shutdown()`：两条退出腿（`main.rs` 的 `RunEvent::ExitRequested`、`process.rs`
  哨兵窗口的 ENDSESSION 腿）里 `process::set_exiting()` 之后的唯一 LAN 动作，只投递不 await。
  接线不是仪式：`set_exiting()` 后 tokio 运行时仍活着、actor 会在日志 flush 窗口内 poll 到，
  而 `AppSink::commit_intent` 不受 `is_exiting` 拦 ⇒ 不接线那段窗口里远端写仍能改配置并排进
  落盘队列，而 `flush_persist` 已跑过 = 「命令回 200 但改动永远不落盘」。
- `SUPERVISOR: OnceLock<Arc<Supervisor>>`：哨兵窗口的 WNDPROC 只有 `hwnd`、摸不到 `AppHandle`
  才留的模块内只读单例（仓内同族口径见 `a2dp_sink.rs` 的 `A2DP_HANDLE`）。

### model.rs（638 行）— 契约层（纯数据 + 纯判定）

- `LanControlOptions`（enabled / port / interface_id，`from_config` 是唯一构造点）、
  `LanPhase`（stopped / starting / running / stopping / failed，界面据此切类名）、
  `LanStatus`（desired + phase + generation + address + error + client_count）、
  `LanInterface`、`LanError`（机器可读码 + 已本地化文本）、HTTP 三型（`BootstrapInfo` /
  `CommandRequest` / `CommandResponse`）、`RemoteConfig` + `project_remote_config`、`Limits`。
- 端口三常量 `DEFAULT_LAN_PORT` = 17890 / `MIN_LAN_PORT` = 1024 / `MAX_LAN_PORT` = 65535
  定义在此（`config.rs` 的 serde 默认值与归一化都复用它们，单一来源）。
- `ERROR_CODES` 与 `error_key` 是全模块**唯一**的错误码表：`error_key` 逐条写字面量键，
  原因见 [17 §1.1](17-多语言与本地化)。✗ 原始系统错误不得上屏（会泄露路径）。

### runtime.rs（2458 行）— 生命周期 actor

- 唯一「起 TCP、结束服务、提交意图」的地方：`Supervisor` 是单条 actor 队列 + 单条 tokio 任务，
  `apply` / `post_restore` / `post_shutdown` / `commit_intent` 都往同一队列投递，串行执行 ⇒
  不存在「两次开线抢同一端口」。`AppSink` 区分 `Live`（真 `AppHandle`）与测试用的记录档。
- **代际 `generation` 的语义**：只在**成功起线**时自增一次，自增点唯一
  （`next_generation`，调用点在 `TcpListener::bind` 成功之后）。同一枚数同时喂给
  `LanStatus.generation` 与新建的 `EventBus`（同源判据见 `AppState::bus`），于是页面与事件
  永远处在同一代上，跨代残留（旧 SSE 队列、旧会话）按代次丢弃。
  ✗ 失败支与关停支各自再加一代——那会造成「界面比事件多一代」，旧封套被当成新代的读出来。
  ⚠ 换代即换 `AuthManager`：旧 Cookie 与旧 CSRF 在新代上不存在，不跨代复用会话。
- `STATUS_EVENT` = `lan-control-status-changed`（本机设置页专属，见 [05 §5](05-命令与事件参考)）。
- 周期复核：绑定网卡消失 / 意图与实况不符时按同一队列收敛，网络与磁盘动作全从这里出发。

### network.rs（1425 行）— 网卡枚举与访问策略

- `enumerate`（`GetAdaptersAddresses`）是**无超时**的阻塞 Win32 调用，只经 `spawn_blocking`
  在子线程跑；✗ 不得在主线程与 `with_config*` 锁内调用。缓冲区块首按 `u64` 对齐，节点偏移由
  系统写入 ⇒ 解析前逐节点校验对齐与长度。
- `is_private_v4`（**只认 RFC 1918 三段**；169.254/16 APIPA、127/8、0/8、100.64/10 一律不算私网）、`peer_allowed`（同子网来源门）、`host_allowed`、
  `origin_allowed`（Host 头只准本机地址形态）、`pick_default_interface`：五个入口都是
  入参的纯函数，本模块不持任何锁。
- 需要 `windows-sys` 的 IpHelper / Ndis / WinSock 三枚模块——`IP_ADAPTER_ADDRESSES_LH` 与
  `SOCKET_ADDRESS` 分落前两者与 WinSock，`IF_OPER_STATUS` 只在 Ndis 导出，缺一枚直接编译失败。

### server.rs（3029 行）— HTTP 层

- `router()` 的形态：来源门（`gate` 中间件）→ 路径白名单 → 公共响应头（CSP / no-store）→
  五个协议端点。常量 `BOOTSTRAP_PATH` / `SESSION_PATH` / `COMMAND_PATH` / `EVENTS_PATH` 都挂在
  `/api/v1/` 下，页面侧只有 `/`、`/popup.html`、`/login.html`；其余路径一律 404（含
  `/settings.html`——本机管理面不从网络可达）。
- `csp_header` / `response_headers`：远端 CSP 的 `script-src` / `style-src` 只放 `'self'`
  ⇒ 内嵌正文里 ✗ 不得出现内联 `style` 属性或内联事件属性（登录壳的注释就是这条的现场）。
- `AppState` 由 `runtime` 在成功起线那一支构造，测试侧用 `tower::ServiceExt::oneshot` 打路由
  ⇒ 本文件不起 TCP、不调 `network::enumerate`。

### dispatch.rs（2960 行）— 远程命令白名单与执行器

- `ALLOWED_COMMANDS: [&str; 38]` 是**定长数组**而非 `&[&str]`：定长让「清单条目数」在编译期
  可见，接 `contains` / 迭代器时按 `&ALLOWED_COMMANDS[..]` 取切片视图。读/写两表
  （`READ_COMMANDS` 15 / `WRITE_COMMANDS` 23）的并集恰为 38 条、无重复，由单测
  `whitelist_equals_read_plus_write_lists` 钉住（往白名单挪进 `update_config` 即转红）。
- `Direction` / `parse_command` / `is_mutation` / `Executor` / `execute`：参数校验、限额预检
  （`hidden_capacity` / `override_capacity`）、执行期与本机命令共用同一批实现。
  ✗ 本文件不落业务逻辑、不定义第二份错误码表（码表在 `model`，系统调用在 `commands`）。

### auth.rs（1282 行）— 会话与秘密

- `AuthManager` / `Session` / `AuthLimits` / `SESSION_COOKIE` / `CSRF_HEADER` /
  `constant_time_eq`；`Clock` + `MonotonicClock` 让失败预算走单调时钟（墙钟改点不影响锁定）。
- 三类秘密（访问码、会话 token、CSRF）**只许活在内存**：不落盘、不进任何级别的日志、
  不进事件 payload、不进 `Debug`/`Display`——`AuthManager` 与 `Session` 因此刻意不 derive
  `Debug`（derive 一旦存在，`{x:?}` 形态的调试输出就能把秘密顺手带进日志）。
  依据：首版是 HTTP 明文 + 同子网可读包，秘密落盘等于多出一条与本服务生命周期无关的读取路径。

### code_store.rs（313 行）— 访问码持久化

- `data/lan_code.txt` 的读盘/写盘**唯一实现点**：`path()` 给真实路径，其余入口一律收
  `&Path`（⇒ 单测能关进临时目录，✗ 生产函数不碰用户真实 `data/`）。提供 `Stored` /
  `load_at` / `load_at_checked` / `save_at` / `is_valid_code`。
- ✓ 「文件的形态 = 访问码的模式」是这里唯一的模式口径，只有两档：文件里有一枚合法码 =
  需要访问码；其余一切（不存在 / 读不到 / 空 / 内容非法）= 不需要访问码。
  ✗ 不得再引第二处**对外**状态位（`Config` 字段、`LanStatus` 字段、任何可读的内存标志）。
  依据：`update_config` 每次保存都 `emit("config-changed", 整份 Config)`，口令进 `Config`
  等于进事件载荷并随快照流到远端配置面，与「三类秘密不进载荷」直接冲突。
- ✓ 档位的对外读数就是 `get_lan_control_access_code` 交出的那枚串（空串 = 不需要码）；
  ⚠ `AuthManager` 的 `open` 是**执行态**，✗ 不得当设置页的档位读数——设置页永远读那枚串。
- ✗ 码值不进任何级别日志、不进 `LanStatus` / 事件载荷 / `title` / `data-*`；日志只许记
  「已记住 / 已改为不需要访问码 / 已重置 / 未能保存」这类动作，本文件一次都不写日志。
- 合法域 6–16 位 `A-Za-z0-9_-`：与随机码同源（`auth.rs::ACCESS_CODE_BYTES` 12 字节经
  `URL_SAFE_NO_PAD` 编码恰为 16 个该集合内的字符）。下界 6 的依据是组合数：64^6 ≈ 6.9×10^10，
  按全局预算 `GLOBAL_ATTEMPTS = 30` / `WINDOW_MS = 60_000`（0.5 次/秒）算穷举下界 ≈ 4.4×10^3 年。
- ✗ `Stored` 不 derive `Debug`（`Custom` 臂装的就是口令本体），断言一律走 `matches!` + `code()`，
  ✗ 不得为省一句 `assert!` 把口令引进 panic 输出。
- ⚠ 落盘本身是用户显式要求的例外，保护级别与 `config.toml` 同级（同目录、同权限）；
  威胁模型是局域网远端，不是能读本机磁盘的本地攻击者。

### events.rs（1567 行）— 本机事件 → 每会话有界队列

- `FORWARDED_EVENTS` 是转发给远端的**全部**事件名（表外事件一律不出本机）；`switch-tab` 与
  `shortcut-recorded` 都不转发——后者是因为快捷键录制器在远端页面**根本不构造**
  （判据与残余见 [04 §9](04-前端架构)），主机键盘的属性对远端无意义。
- `EventBus` / `Subscriber` / `SubscriberStream` / `EventBusSlot` / `install_listeners`：
  入队只用 `try_send`（满即置 resync），✗ 不得改成 `send().await`——回调跑在 `emit` 的调用线程
  上（多数是本机主线程），等通道等于让主线程等一个远端读者（AGENTS 纪律 5）。
- `config-changed` 的远程分支走 `from_value::<RemoteConfig>` 反序列化，复用 `model` 的同一份
  字段清单，✗ 消费点不写第二份。

### assets.rs（469 行）— 编译期内嵌正文与路径表

- `ASSETS`（路径 → MIME → 内容）+ `POPUP_PATH` / `LOGIN_PATH` + `render_popup_html()` +
  `mime_of`。内容由 `include_str!` 从 `src-tauri/dist` 取磁盘副本。
- ✗ 不得改成「按请求路径读磁盘」：MSIX 下安装目录只读，且 `frontendDist` 本身已编译期内嵌
  ⇒ 运行期读盘在发布件里必然 404。
- 白名单即「编译期内嵌的文件清单」：popup 或登录页新增依赖必须同批登记，漏登记在真机上表现为
  该条引用 404、页面半瞎（`check.mjs` 只查磁盘与 HTML 引用一致，运行期那一档看不见）。
  引用集 ↔ 登记集的双向对账由本文件末尾的用例兜（清单见 [04 §9](04-前端架构)）。
- `render_popup_html()` 只做一次 `replacen("<body>", "<body data-runtime=\"lan\">", 1)`
  ⇒ 磁盘上的 `popup.html` 永不含该属性，运行时标记只在服务出口注入。

## 支撑域

### battery_notify.rs（719 行）— 电池/设备状态通知

低电量提醒、充电状态等系统通知的判定与去重。与 `audio_notify.rs` 同构的「事件 → 通知」管道。

### config.rs（3027 行）— 配置单例

- `Config` 结构 **48 字段**（`config.rs:189-353`；⚠ 行号随重构漂移，**以符号名 `Config` 检索为准**），serde 序列化 TOML 存 `process::writable_root()` 下（MSIX 下安装目录只读，见 AGENTS.md 持久化路径纪律）
- `with_config / with_config_mut` 闭包式访问；`with_config_mut` 内含脏检查（序列化内容与上次比对，未变化跳过写盘）+ 原子写入（先写临时文件再 rename 替换）
- `log_once` 防日志刷屏
- `LogRetention` 枚举控制日志保留策略

### i18n.rs（290 行，as-of 主仓 `748f43d`）— 界面文案的唯一取值层

`feat/i18n` 新增。`Locale` 枚举（`ZhCn` / `EnUs`）+ `include_str!` 编译期内嵌两份语言包 +
`OnceLock` 缓存的解析表 + 当前语言的 `AtomicU8`。对外只六个入口：
`current()` / `set()` / `t()` / `tf()` / `raw_pack()`（前端取包）/ `locale_codes()`
（配置域 `VALID_LANGUAGES` 直接取它，保证「配置取值集 = 包集合」同源）。

- ✓ 读语言不加锁：读点在托盘重建、任务栏绘制线程、通知线程三处（架构纪律 1/2）
- ✓ 回落链唯一实现点是 `lookup_in`：当前语言包 → `en-US` → 键名本身（漏翻必须显眼）
- ⚠ `system_default()` 必须缓存：`normalize_config` 在 CONFIG 锁内被调用，未缓存即「持锁做 FFI」
- ✗ 本模块只做「取文案」，不碰 UI 构造；`resolve_system` 的英文分支未实测

机制、实测边界与已知缺口全部在 [17-多语言与本地化](17-多语言与本地化)，此处不重复判据。

### process.rs（1147 行）— 进程级基础工具集

模块名沿用历史。内容：`append_log` 日志子系统（exe 同目录 `logs/` 子目录，按天轮转 `debug_{YYYYMMDD}.log`，once 模式写 `debug_once_{pid}.log`，GetLocalTime 本地时间戳）、`clean_old_logs` 按保留天数清理（跳过当前活动文件）、`to_wide` 宽字符转换、`load_library`/`get_proc_address`（kernel32 LoadLibraryA/GetProcAddress 封装，audio_policy/xinput 共用）、`shell_open` 及各类系统面板打开器（声音控制面板四页/设置页 ms-settings 跳转/sndvol）。约三分之二模块依赖它，新增跨模块基础工具优先落此处。

### commands.rs（1857 行）— Tauri 命令薄封装层

46 个 #[tauri::command]，职责限于：参数校验 → 调用域模块 → 写配置 → emit 相应事件。值得注意的实现：

- `update_config`：整包替换并广播 config-changed
- `set_hotkey_config / set_device_shortcut / remove_device_shortcut`：写配置后调 shortcut 域同步注册
- 阻塞操作在 tokio blocking 线程执行（commands.rs:36 辅助函数）

### shortcut.rs（509 行）— 全局快捷键

tauri_plugin_global_shortcut 封装：启动注册、`sync_device_shortcuts` 配置变更后增量重注册、录制期间 `SHORTCUT_RECORDING` 门禁（防止录制中触发已有快捷键）、触发后 emit `shortcut-recorded` 或直接执行动作。

### update.rs（737 行）— 更新检测

- `winhttp_get`：手写 WinHTTPS GET（session/connect/request/close 四段式，中文错误分类提示）
- GitHub Releases API 拉取 → 过滤 draft/prerelease（含测试版开关）→ 版本号比较（正确处理预发布号语义）
- `LAST_STATUS` 全局缓存最近一次检查结果（成功与失败均存），供关于页 infobar 持久展示与 `get_update_status` 命令读取
- `check_and_store`：spawn_blocking 包裹 + 任务级失败不覆盖旧状态的区分逻辑

### app_icon.rs（643 行）— 应用图标服务

`get_process_name_by_pid`（exe 版本信息 FileDescription 优先）/ `get_app_icon_by_pid`：进程图标提取 → PNG 编码 → data URL → LRU 缓存（Arc<str> 共享，免克隆）。exe 路径查询双路径：`query_exe_path_by_openprocess`（低权限 OpenProcess + 长路径安全，PROCESS_QUERY_LIMITED_INFORMATION）为主，PPL 等受保护进程降级走 `query_exe_path_by_nt`（NtQuerySystemInformation SystemProcessIdInformation，纯内核查询无需打开句柄）。NT 返回的 `\Device\HarddiskVolumeN\...` 设备路径经 `normalize_image_path` 枚举本机盘符（GetLogicalDriveStringsW + QueryDosDeviceW）转回 Win32 路径。
