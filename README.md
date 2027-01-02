# Potato Craft Launcher（PCL2 CE 2.15.1 液态玻璃改版）

> 当前版本：**v3.0**。基于 [PCL Community Edition (PCL-CE)](https://github.com/PCL-Community/PCL-CE) 2.15.1 源码的二次开发改版，已更名为 **Potato Craft Launcher**，使用像素土豆图标，主程序文件名为 `PCL_64X.exe`，保留原版全部功能，新增以下特性（全部在程序本体源码级实现，不依赖外部工具）：

- **Potato Craft Launcher 品牌**：窗口标题、关于页、程序元数据与任务栏名称改为 Potato Craft Launcher，图标替换为像素风土豆；程序文件名更改为 `PCL_64X.exe`；顶部移除 CE 徽标与「CE」字样
- **更新源改为本仓库**：设置 → 软件更新 的「检查更新」改为查询 `iu88888/Potato-Craft-Launcher` 的 GitHub Release，并在页面显示土豆图标与 Potato Craft Launcher 版本信息；不再被上游 PCL-CE 自动更新覆盖
- **模组自动汉化**：扫描整合包内缺失中文的模组（`en_us`→`zh_cn`），支持本地汉化包补齐、Google 批量 + MyMemory 并发机翻、翻译缓存、一键导出汉化资源包并写入 `options.txt`
- **液态玻璃**：完整窗口级亚克力模糊（DWM + 窗口级背景模糊），支持主题色同色系着色；`PCL\glass.json` 可配置，设置→个性化顶部提供液态玻璃卡片（3 开关 + 3 滑块）
- **全局窗口同步**：主窗口、PCL 全部弹窗/对话框（消息框、输入框、选择框、Markdown、验证服务器、登录框）以及外部“内存优化完成”弹窗全部同步当前浅/深模式、配色与液态玻璃风格
- **插件生态**：内置 `IPclPlugin` 插件接口、插件管理页与示例插件（`PCL.Plugin.Sample`），插件放入 `PCL\Plugins` 自动加载
- **圆润无边框窗口**：Windows 11 圆角 + 去除多余外框与投影
- **多彩配色**：解锁 15 种主题配色（天空蓝/龙猫蓝/死机蓝/暮光紫/绯红/落日橙/琥珀金/青柠绿/翡翠绿/松石青/天青蓝/靛蓝/星云紫/品红/樱花粉），选择即生效并自动切换对应浅/深色模式
- **解锁限制**：取消个性化限制与 Minecraft 下载限制
- **联机大厅修复**：内置官方联机服务密钥兜底，恢复联机大厅公告、NAT 检测与创建/加入大厅
- **界面精简**：语言页移除国际化宣传横幅与相关按钮；软件更新页移除 Mirror 酱 CDK 行；移除「设置 → 软件信息」标签页及其「关于」卡片；移除反馈页的「提交反馈」卡片及等待处理/已完成/已忽略/重复等反馈列表卡片；「停止使用 PCL CE」改为「停止使用 PCL」
- **意见反馈**：已从设置 → 个性化移至设置 → 反馈 顶部，提供意见反馈卡片，支持一键发送邮件或复制邮箱：**w18681823915@outlook.com**

## 下载

前往 [Releases](../../releases/latest) 下载：

- `PotatoCraftLauncher_v3.0.zip`：解压后得到 `PCL2_CE` 文件夹，双击 `PCL_64X.exe` 即可使用（与原版发布包相同的便携结构，解压即用）

详细说明见 [改版使用说明.md](改版使用说明.md)，截图见 [docs/screenshots](docs/screenshots)。

---

**以下为上游 PCL Community Edition 原始 README：**

**简体中文** | [English](README-EN.md) | [繁體中文](README-ZH_TW.md)

<div align="center">

<img src="https://raw.githubusercontent.com/PCL-Community/PCL-CE/dev/PCL.Launcher/Assets/Images/icon.svg" alt="Logo" width="80" height="80">

# PCL Community Edition

[![Stars](https://img.shields.io/github/stars/PCL-Community/PCL-CE?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiI+PHBhdGggZD0iTTggLjI1YS43NS43NSAwIDAgMSAuNjczLjQxOGwxLjg4MiAzLjgxNSA0LjIxLjYxMmEuNzUuNzUgMCAwIDEgLjQxNiAxLjI3OWwtMy4wNDYgMi45Ny43MTkgNC4xOTJhLjc1MS43NTEgMCAwIDEtMS4wODguNzkxTDggMTIuMzQ3bC0zLjc2NiAxLjk4YS43NS43NSAwIDAgMS0xLjA4OC0uNzlsLjcyLTQuMTk0TC44MTggNi4zNzRhLjc1Ljc1IDAgMCAxIC40MTYtMS4yOGw0LjIxLS42MTFMNy4zMjcuNjY4QS43NS43NSAwIDAgMSA4IC4yNVoiIGZpbGw9IiNlYWM1NGYiLz48L3N2Zz4=&logoSize=auto&label=stars&labelColor=444444&color=eac54f)](https://github.com/PCL-Community/PCL-CE/)
![GitHub Release](https://img.shields.io/github/v/release/PCL-Community/PCL-CE?label=release&logo=github&style=for-the-badge)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/PCL-Community/PCL-CE/build-test.yml?style=for-the-badge)

[![Issues](https://img.shields.io/github/issues/PCL-Community/PCL-CE?style=for-the-badge&label=issues&labelColor=444444&color=1F883D&logo=github)](https://github.com/PCL-Community/PCL-CE/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/PCL-Community/PCL-CE?style=for-the-badge&label=pull%20requests&labelColor=444444&color=1F883D&logo=github)](https://github.com/PCL-Community/PCL-CE/pulls)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/PCL-Community/PCL-CE/total?style=for-the-badge)
[![哔哩哔哩](https://img.shields.io/badge/动态-bilibili-00A4DB?style=for-the-badge&labelColor=444444&logo=bilibili)](https://space.bilibili.com/3546847192811755/dynamic) <br />

<a href="https://trendshift.io/repositories/21800?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-21800" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/21800/weekly?language=C%23" alt="PCL-Community%2FPCL-CE | Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/21800" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/21800" alt="PCL-Community%2FPCL-CE | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

[社区版下载](https://github.com/PCL-Community/PCL-CE/releases/latest) |
[上游存储库](https://github.com/Meloong-Git/PCL)

[提交问题](https://github.com/PCL-Community/PCL-CE/issues/new/choose) |
[贡献指南](https://github.com/PCL-Community/PCL-CE/wiki/开发指南)

</div>

PCL CE 是基于 PCL 开源代码二次开发的社区版本，包括了主线暂未制作的功能和改进！

社区版的版本号与主线并非严格对应关系，也请不要向官方仓库反馈社区版问题。

欢迎大家来用用看！

**开发群:** [599620549](https://qm.qq.com/q/PNQA4Md8wc)[✦](https://t.me/+78XW2bUOvKJjMTZl) | **用户 1 群:** [1028074835](https://qm.qq.com/q/qrMGJo8BQQ) | **用户 2 群:** [1070029541](https://qm.qq.com/q/lBywbDMWhG)

## 💻 支持平台

| 操作系统 | 支持情况 | 环境要求 |
|---|---|---|
| Windows 10 1809 (17763) 或更高 | ✅ 完整支持 | [.NET 10 Desktop Runtime](https://get.dot.net/10) |
| Windows 8 - Windows 10 1809 (17763) | ⚠️ 理论能跑，酌情提供社区支持 | [.NET 10 Desktop Runtime](https://get.dot.net/10) |
| Windows 7 或更低版本 | ❌ 不支持 | / |
| macOS / Linux / 其他操作系统 | ⚠️ 仅跨平台开发支持（交叉编译） | [.NET 10 SDK](https://get.dot.net/10) |

**✅ 完整支持**：尽可能提供一切相关支持，但必须确保启动器为最新版本。

**⚠️ 理论能跑，酌情提供社区支持**：PCL CE 应该可以在这些平台上运行，但不保证功能完全可用。你可能需要升级到完整支持的系统版本以获得进一步社区技术支持。

**❌ 不支持**：PCL CE 在这些平台的可用性较低，甚至压根打不开。请升级操作系统以使用 PCL CE。

**⚠️ 仅跨平台开发支持（交叉编译）**：PCL CE 的源代码可以在 macOS 与 Linux 平台编译，但无法直接运行。作为开发者，你可以在这些平台上进行开发，然后将编译产物转移到 Windows 系统测试。

**注**：    
社区仅对最新版本的启动器提供支持。    
取决于部分问题的特殊性（如系统不完整），有时你仍然必须升级操作系统以继续获得支持。    
PCL CE 始终建议使用最新版本的操作系统以获得最佳体验。    
你仍然可以尝试在不受支持的系统上使用 PCL CE，但可能会遇到很多额外问题。

## 🔒 许可证

- `Plain Craft Launcher 2/` 使用 [自定义许可证](https://github.com/PCL-Community/PCL-CE/blob/dev/Plain%20Craft%20Launcher%202/LICENCE)
- `其余所有目录` 使用 [Apache License 2.0](https://github.com/PCL-Community/PCL-CE/blob/dev/LICENSE)

## 🌟 统计数据
![Alt](https://repobeats.axiom.co/api/embed/3e46296e6e3a134991a783480fd2f62723bb0353.svg "Repobeats analytics image")

[![Star History Chart](https://api.star-history.com/chart?repos=PCL-Community/PCL-CE&type=date&legend=top-left&sealed_token=Ts-GaAXJ5nb9fJERusrXneo05pfZ83tMhReHJ98nmmlemBTqHS5Ozocdep1MTMdsX-6CRiQH9TqiS1Kk7SxjTfk02eUOxnm25oHff6TLLvrY7pGujOkU1IwjVFQLE-5GJYogutJAyI78jujBlOnpk3J2OKAY1PBhmkyUOzW1C1sdz5BzPbj2eBbJGvDx)](https://www.star-history.com/?repos=PCL-Community%2FPCL-CE&type=date&legend=top-left)

**此页浏览量**（总计 / 今日）：[![Hits](https://hits.zkitefly.eu.org/?tag=https://github.com/PCL-Community/PCL-CE)](https://hits.zkitefly.eu.org/?tag=https://github.com/PCL-Community/PCL-CE&web=true)
## ❤️ 贡献者

[![](https://contrib.rocks/image?repo=PCL-Community/PCL-CE)](https://github.com/PCL-Community/PCL-CE/graphs/contributors)
