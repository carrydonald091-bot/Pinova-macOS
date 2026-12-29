# Pinova Desktop for macOS (Ventura 13 Intel x64 / Hackintosh i5)

> **Pinova** 是一款面向嵌入式开发、创客与全国大学生电子设计竞赛（NUEDC）的**桌面级嵌入式电路与固件 EDA 工作台**。本仓库发布专为 **macOS Ventura 13+（Intel x86_64 / i5 黑苹果深度适配）** 构建的独立桌面发行版。

---

## 🎯 这个项目解决了什么问题？

传统嵌入式与电赛开发往往需要在五六个割裂的软件之间来回切换（原理图软件 + 串口助手 + 示波器 + IDE + 仿真网页 + 烧录器），而在 **macOS Ventura 13 Intel（尤其是黑苹果 i5 核显/独显机型）** 上，还常遇到 Electron/Chromium 黑屏、未签名应用被系统拦截、以及把 `.app` 移入 `/Applications` 后因只读目录报错等问题。

**Pinova macOS 版一次性解决以下 4 大痛点：**

1. **一站式软硬闭环 EDA 工作台（去网页化、纯桌面软件体验）**
   - 集成 **Monaco 代码编辑器** + **嘉立创 EDA 专业版风格 2D 原理图画布**（90° 正交 / 45° PCB 折线 / 直线 / 飞线）+ **器件电气属性与实时连接网络检查器**（支持 `0°/90°/180°/270°` 正交步进、引脚悬停联动、内建参考电路软件内直接载入）。
   - 支持 **ESP32 / ESP32-S3 / STM32F103 & F411 / STC89C52 51单片机 / Arduino / RP2040** 与 **WASM-ngspice 模拟仿真**，自带实时串口监视器、示波器/PID 调参台、ERC 电气防烧板检查、BOM 物料清单与硬件烧录台。
2. **macOS Ventura 13 Intel x64 / 黑苹果 i5 深度防黑屏适配**
   - 原生 Intel `x86_64` Mach-O 运行时（Electron 35.7.5，`LSMinimumSystemVersion = 12.0`），**无需 Rosetta**，原生运行于 Intel i5 / i7 / Xeon 黑苹果与白苹果。
   - **默认启用纯软件 2D 合成器**，彻底根除黑苹果核显/独显在 Ventura 13 下常见的 Metal / Dawn 交换链黑屏假死，同时风扇更安静。
   - 原生 macOS `hiddenInset` 交通灯标题栏、完整原生应用菜单（`Cmd+C/V/X/A/Z/Q` 正常可用）、Dock 图标唤醒。
   - 数据、工程库与加密密钥自动写入 `~/Library/Application Support/Pinova`（文件权限 `0600`），可直接将 `Pinova.app` 拖入 `/Applications` 目录长期使用。
3. **集成式统一设置中心（Orca + Antigravity 风格）**
   - **本机智能体自检清单**：一键自动扫描本机已安装的 `Antigravity (agy)`、`Codex`、`DeepSeek Harness (dsh)`、`Claude Code`、`OpenCode`、`Gemini CLI`、`Cursor`、`Ollama`，清晰展示检测状态、可执行路径与启用开关。
   - **多提供商 API 密钥增删改查**：像成熟商业软件一样自由**添加、切换、连通测试与删除**多个 API 密钥（支持 DeepSeek、Google Gemini、OpenAI、Anthropic Claude、本地离线 Ollama 及任意自定义 OpenAI 兼容端点）。
   - **运行环境与账户统一归位**：后台保活与托盘设置、GitHub CLI / Token / 离线工程师档案登录全部整合在设置面板内，动效丝滑统一。
4. **本地安全与可信状态表达**
   - 所有本地守护进程严格绑定 `127.0.0.1` 回环地址，强制 `X-Pinova-Csrf` 与 `X-Bridge-Token` 双重鉴权，拒绝局域网未授权访问与跨站请求。
   - 状态栏明确拆解「代码编译 / 电路规则检查 / 仿真运行 / 实板连接」四层状态，消除含混提示。

---

## 📦 下载与快速运行（macOS Ventura 13 Intel x64）

### 1. 下载发行包
前往本仓库 [**Releases › v1.6.3**](https://github.com/carrydonald091-bot/Pinova-macOS/releases/tag/v1.6.3) 下载：
- `Pinova-Desktop-v1.6.3-macOS-Intel-x64.tar.gz`（约 158 MB）
- `Pinova-Desktop-v1.6.3-macOS-Intel-x64.SHA256.txt`（完整性校验）

### 2. 解压并启动（推荐终端执行）
> ⚠️ 请在 **macOS 端**解压 `.tar.gz`（不要在 Windows 上解压后再拷贝），以完整保留 `.framework` 软链接与 Mach-O 可执行权限。

```bash
# 可选：校验文件完整性
shasum -a 256 Pinova-Desktop-v1.6.3-macOS-Intel-x64.tar.gz

# 解压到当前目录
tar -xzf Pinova-Desktop-v1.6.3-macOS-Intel-x64.tar.gz
cd Pinova-Desktop-v1.6.3-macOS-Intel-x64

# 一键清除未签名应用隔离属性 (xattr -cr) 并启动 Pinova.app
./双击安装并启动-Pinova-macOS.command
```

也可以在访达（Finder）中直接双击 `双击安装并启动-Pinova-macOS.command`。首次启动确认运行正常后，可将 `Pinova.app` 拖入 `/Applications` 文件夹。

### 3. 前置环境要求
- **系统**：macOS 12 Monterey / **macOS 13 Ventura** / macOS 14+（Intel `x86_64`）
- **Python 3**：系统需已安装 `python3`（推荐 Python 3.10–3.12，用于驱动本地 `127.0.0.1` 硬件仿真/烧录服务；如需实体开发板串口烧录，可按需执行 `pip3 install pyserial esptool`）

---

## 🛠️ v1.6.3 主要特性一览

| 模块 | 说明 |
| --- | --- |
| 器件属性与引脚检查器 | 嘉立创 EDA 风格 2×2 电气属性、`0°/90°/180°/270°` 正交步进、实时连线网络表、内建参考电路软件内直接载入 |
| 本机智能体自检 | 自动扫描本机 CLI 智能体（`/usr/local/bin`、`/opt/homebrew/bin`、`~/.local/bin`），实时展示已检测数量与开关 |
| API 密钥管理 | 支持多通道自由添加 / 删除 / 切换 / 测试，凭据以 `0600` 权限落盘本机 |
| 黑苹果防黑屏 | 默认纯软件 2D 合成器，规避 Ventura 13 Intel iGPU / 黑苹果 GPU 驱动黑屏 |

---

## 📄 开源协议与声明

- 本项目遵循 **AGPL-3.0-only** 开源协议（详见发行包内 `LICENSE` 与 `NOTICE.md`）。
