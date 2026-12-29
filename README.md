# CozyFocus OBS Lite

纯本地离线的 **OBS Studio 28+** 自习 / 写代码 / 绘画直播番茄钟与任务清单组件（免费体验版）。

无需账号、无云端依赖、无水印、无月费订阅，解压后作为 OBS 浏览器源即可直接使用。

- **国内下载（夸克网盘，速度更快）**：[https://pan.quark.cn/s/32edca23387f](https://pan.quark.cn/s/32edca23387f)
- **国内 Pro 完整版（爱发电）**：[https://afdian.com/a/CozyCraft](https://afdian.com/a/CozyCraft)
- **International Pro Edition ($9 one-time)**: [Ko-fi Shop](https://ko-fi.com/s/272523ddcf) · [Gumroad](https://cozycrafttools.gumroad.com/l/cozyfocus-pro)

![CozyFocus Demo](assets/demo.gif)

---

## 3 步快速使用（OBS Studio 28+）

1. 下载本仓库中的 `widget_lite.html`（或从上面的夸克网盘下载压缩包解压）到本地固定文件夹（支持中文与空格路径）。
2. 打开 OBS → **来源（Sources）** → `+` → **浏览器（Browser）** → 命名为 `CozyFocus`。
3. 取消勾选 **本地文件**，将 `widget_lite.html` 的本地 `file:///` 地址粘贴到 **URL** 栏，尺寸设为 `480 × 640`（卡片模式）或 `1280 × 120`（横条模式）。

---

## Lite 免费版 vs Pro 完整版

| 功能 | Lite 免费版（本仓库） | Pro 完整版（[爱发电获取](https://afdian.com/a/CozyCraft)） |
| :--- | :---: | :---: |
| 纯本地 `file:///` 离线运行、零水印 | ✅ | ✅ |
| 60 格精密表盘番茄钟 + 任务清单展示 | ✅ | ✅ |
| **OBS 自定义停靠控制台（`control.html`）**（播中随时增删任务、启停/加减时） | — | ✅ |
| **可视化配置工作台（`customizer.html`）**（实时预览、对比度检测、一键生成 URL） | — | ✅ |
| 4 套内置主题（温馨咖啡馆 / 磨砂玻璃 / 鼠尾草植物 / Lo-Fi 像素）+ 自定义强调色 | 1 套基础外观 | ✅ 全部 4 套 + 自定义色 |
| OBS WebSocket v5 双向同步 + 下播总结卡 + 离线图文安装指南 | — | ✅ |

---

## 获取 Pro 完整版 / 支持开发

如果你在直播或日常专注中使用它并希望解锁完整的 OBS Dock 控制台、可视化定制工作台和全部主题，欢迎前往我的爱发电主页支持：

👉 **[https://afdian.com/a/CozyCraft](https://afdian.com/a/CozyCraft)**

---

## English Quick Intro

**CozyFocus OBS Lite (v1.0.9)** is a 100% offline, zero-watermark Pomodoro timer & task list browser overlay for **OBS Studio 28+**.

- Add `widget_lite.html` as an OBS Browser Source (`480×640` for Card or `1280×120` for Bar). Leave **Local file** unchecked and paste the full `file:///` URL.
- **v1.0.9 Update:** Active program scene gets chime priority in multi-scene & Studio Mode (no double chime); hidden scenes run through a background Worker so timers stay accurate; clear on-screen notices if "Local file" is ticked or WebSocket auth fails.
- **Compatibility:** Tested on Windows 11 + OBS Studio 32.2. macOS, Streamlabs, TikTok LIVE Studio, and mobile apps are untested.
- Need the interactive **OBS Custom Browser Dock**, **Visual Customizer**, **4 built-in themes**, and **OBS WebSocket v5 sync**? Get **CozyFocus Pro ($9 one-time)** on [Ko-fi](https://ko-fi.com/s/272523ddcf) or [Gumroad](https://cozycrafttools.gumroad.com/l/cozyfocus-pro) (or [Afdian](https://afdian.com/a/CozyCraft) for China/Alipay/WeChat Pay).
