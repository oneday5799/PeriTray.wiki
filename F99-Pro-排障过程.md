# F99 Pro 排障过程

记录 AULA F99 Pro（3554:FA09）在 Windows 上的电量读取排查全过程，供后续参考。

## 设备概况

- 型号：AULA F99 Pro / X99 Pro
- VID:PID：`3554:FA09`（2.4G 无线接收器）
- HID 接口：7 个集合，其中集合 1（Usage Page `0xFF02`，Usage `0x02`，Interface 1）为厂商控制通道
- 协议：Report ID `0x13`，20 字节 Output/Input Report
- 参考实现：[aula-x99-pro-driver-linux](https://github.com/...)（Python hidapi, Linux hidraw）、[AULA-F99-PRO-OpenRGB](https://github.com/...)（Python hidapi, Windows）

## 排查时间线

### 第一轮：标准 HID API（v1.3.1-beta.1）

**尝试路径**：`write()`（WriteFile → 中断 OUT 端点）

**结果**：`ACCESS_DENIED`

**结论**：设备中断 OUT 端点被系统 kbdclass 驱动独占，标准 `write()` 不可达。

> 后经核实：ACCESS_DENIED 可能来自错误接口（键盘集合 0x01/0x06），而非厂商集合（0xFF02）。此结论需修正。

### 第二轮：Feature Report（v1.3.1-beta.2）

**尝试路径**：`send_feature_report()`（HidD_SetFeature → 控制端点）

**结果**：`INVALID_FUNCTION`

**结论**：设备 HID 描述符不含 Feature Report 定义。`HidD_SetFeature` 返回 `ERROR_INVALID_FUNCTION`。

### 第三轮：Output Report（v1.3.1-beta.3）

**尝试路径**：`send_output_report()`（HidD_SetOutputReport → 控制端点 SET_REPORT）

**结果**：`send_output_report` 返回成功，但 `read_timeout` 始终超时无响应。

**结论**：`HidD_SetOutputReport` 走控制端点（SET_REPORT），设备固件不响应控制端点命令。设备只听中断 OUT 端点。

### 第四轮：HID Report Descriptor 诊断（v1.3.1-beta.4）

**操作**：用 `get_report_descriptor()` 转储全部 7 个集合的 HID 描述符。

**发现**：
- 集合 1（0xFF02, ifc=1）描述符确认 Report ID `0x13` 为 Output Report（`0x91 00`）+ Input Report（`0x81 00`），**无 Feature Report**
- 其余 6 个集合为键盘（0x01/0x06）、多媒体（0x0C/0x03）、系统控制（0x01/0x03）、NKRO（0x01/0x07）、鼠标（0x01/0x07）、Feature（0xFF04/0x06）
- 确认集合 1 为正确的控制通道

**结论**：三条路径全部验证失败，暂时标记为不支持。

### 关键转折：OpenRGB 项目发现

发现 [AULA-F99-PRO-OpenRGB](https://github.com/...) 项目使用 Python `hidapi` 在 Windows 上成功与 F99 Pro 通信。

**核心差异分析**：

| API | Windows 函数 | 端点 | F99 Pro |
|-----|-------------|------|---------|
| `write()` | `WriteFile` | 中断 OUT | ✅ OpenRGB 验证可行 |
| `send_output_report()` | `HidD_SetOutputReport` | 控制端点 SET_REPORT | ❌ 固件不响应 |
| `send_feature_report()` | `HidD_SetFeature` | 控制端点 | ❌ 描述符未定义 |

**假设**：`kbdclass` 只锁**键盘集合**（Usage Page `0x01`/`0x06`）的中断 OUT 端点。**vendor 集合**（Usage Page `0xFF02`）的中断 OUT 端点**未被锁定**，`write()` = `WriteFile` 可以自由写入。

### 第五轮：write() 实测（v1.3.1-beta.5）

**操作**：改用 `write()`（WriteFile → 中断 OUT）+ `read_timeout` 循环 poll（30ms×16）。

**结果**：
- 集合 1（0xFF02, ifc=1）：`write()` **成功**（WriteFile 返回 OK，无 ACCESS_DENIED），但 `read_timeout` 500ms 内**无任何数据返回**
- 集合 2（0xFF04, ifc=1）：`write()` 失败 `WriteFile: (0x00000001) 函数不正确`

**关键发现**：
- vendor 集合的中断 OUT **确实不被 kbdclass 锁**（write 成功）
- 但设备**不回复**中断 IN 响应
- C hidapi 与 Rust hidapi 机制完全一致（均调用 `WriteFile` / `ReadFile`），排除 API 路径差异
- OpenRGB 项目的 Python `hid.write()` 底层也调用 `WriteFile`，理论上相同

**可能原因**：
1. Windows HID 类驱动的多集合路由：每个集合有独立设备栈，`ReadFile` 可能无法跨集合接收响应
2. 固件差异：Windows 端固件可能需要不同的命令格式或初始化序列
3. 设备状态：可能需要先发送特定命令激活 vendor 通道

**结论**：F99 Pro 在 Windows 上**暂不支持**。write 可达但设备不回复，根本原因待进一步排查（可能需要 WinUSB/libusb 直接访问 USB 端点）。

## 最终状态

### 传输层

```
发送：write()（WriteFile → 中断 OUT 端点）
接收：read_timeout()（ReadFile → 中断 IN 端点）
目标集合：vendor 集合（Usage Page >= 0xFF00），优先 0xFF02
```

### 协议格式

**请求**（20 字节）：
```
[0]  0x13 (Report ID)
[1]  0x0B (CMD_GET_FIRMWARE)
[2..19] 0x00 (padding, 设备不校验请求校验和)
```

**响应**（20 字节）：
```
[0]  0x13 (Report ID)
[1]  0x0A (响应 cmd, 注意不是 0x0B)
[2]  总页数（单页=0x01）
[3]  页索引（0x00）
[4]  数据长度（0x04）
[5]  固件版本
[6]  电量百分比（1..=100 有效）
[7]  连接类型（0x01=无线）
[8..18] 保留
[19] 校验和 sum(buf[0..19]) & 0xFF
```

### 响应等待策略

采用 OpenRGB 风格循环 poll：
- 单次 `read_timeout(30ms)`，循环至 `500ms` deadline
- 快速失败：连续空读即可判定无响应，~120ms 内返回错误
- 设备正常响应 ~30-50ms

### 设备选择

vendor 集合排序优先级：`0xFF02 > 0xFF04 > 其他 FFxx`

protocol.md 明确"both 0xFF02 and 0xFF04 accept commands"，0xFF02 为文档首选。

## 参考资料

- [aula-x99-pro-driver-linux PROTOCOL.md](https://github.com/...) — 协议规范
- [AULA-F99-PRO-OpenRGB kb.py](https://github.com/...) — 参考实现（Python hidapi，未验证 Windows 实际可用性）
- [hidapi Windows 源码](https://github.com/...) — `write()` = `WriteFile`, `send_output_report()` = `HidD_SetOutputReport`
- [11-支持设备列表](11-支持设备列表) — 设备清单
