# Software Stack · 个人软件栈

记录个人日常工作、开发与生活中使用的软件，以及为完善现有工作流而自行开发的辅助工具。

以轻量、高效、稳定、易维护为选择原则，优先考虑开源软件，并根据实际使用需求持续调整。

- [开发与命令行](#开发与命令行) · [文本编辑与文档](#文本编辑与文档) · [AI 与语言辅助](#ai-与语言辅助)
- [网络与下载](#网络与下载) · [安全与桌面效率](#安全与桌面效率) · [图像浏览与分析](#图像浏览与分析) · [音视频播放](#音视频播放) · [游戏与性能监控](#游戏与性能监控)
- [维护说明](#维护说明) · [安装包清单](installers/清单.md) · [附录](#附录)

## 开发与命令行

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [Git](https://git-scm.com/install/windows) | 分布式版本控制工具，用于管理代码、文档及项目变更历史。 | 日常项目版本管理，与 GitHub 配合使用。 |
| [PowerShell](https://github.com/PowerShell/PowerShell) + [Oh My Posh](https://github.com/JanDeDobbeleer/oh-my-posh) | 命令行与脚本自动化环境，搭配可定制的终端提示符。 | PowerShell 负责命令执行和自动化，Oh My Posh 展示 Git 状态与路径等信息。 [终端配置](#oh-my-posh-与-powershell-模块) |
| [WinMerge](https://winmerge.org/downloads/) | 开源文件与目录比较、差异分析及合并工具。 | 用于代码、配置文件和目录差异检查，可作为 Beyond Compare 的替代方案。 |

## 文本编辑与文档

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [Notepad4](https://github.com/zufuliu/notepad4) | 轻量级 Windows 文本及代码编辑器，支持语法高亮、编码转换和文本搜索。 | 侧重启动速度、资源占用及大文件编辑。搭配自研 [Sidebar](#windhawk-插件) 的 Notepad4 内嵌侧栏，实现多文档管理与 Markdown 预览。 |

## 网络与下载

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [FluxDown](https://github.com/zerx-lab/FluxDown) | 基于 Rust 的多协议下载管理器，支持并行下载、断点续传及浏览器扩展集成。 | 作为 IDM 的替代选择，重点关注浏览器下载接管与网页媒体嗅探能力，搭配下方自研 Smart Range 插件增强多线程下载。 |
| [Smart Range（智能分段）](https://github.com/Ancho5515/fluxdown-plugin-smart-range)（自研） | FluxDown 的 HTTP Range 增强插件，支持主动分段探测、目录级规则学习及下载中尝试多线程，探测失败时回退原生策略。 | 搭配 FluxDown 使用（最低 0.6.14）；下载慢时右键选择「尝试多线程（可能重下）」，无需提前暂停。通过 [Release](https://github.com/Ancho5515/fluxdown-plugin-smart-range/releases/latest) 安装 `.fxplug`；[官方市场收录进度](https://github.com/Ancho5515/fluxdown-plugin-smart-range/issues/5)。 |
| [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) | 开源图形化网络代理客户端，支持规则分流与代理配置管理。 | 用于日常网络代理及规则管理。 |
| [Wireshark](https://www.wireshark.org/download.html) | 开源网络协议分析工具，支持数据包捕获、协议解析与过滤。 | 用于网络通信调试、协议分析及故障排查。 |

## AI 与语言辅助

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [ChatGPT](https://chatgpt.com/download/) | AI 助手，支持自然语言问答、代码辅助、资料分析和文档处理。 | 用于技术研究、编程、信息整理及日常知识查询。 |
| [Codex](https://openai.com/codex/) | 用于编写、审查和验证代码的 AI 编程助手。 | [本机 Skill 与插件清单](appendix/codex/清单.md) |
| [magpie](https://github.com/yetone/magpie) | AI 编程工具的多账号与订阅额度管理工具，支持账号切换、额度监控及自动切换。 | 主要用于管理多个 Codex 订阅账号，按需使用仅切换 Codex 登录模式，避免将请求经由本地代理转发。 |
| [codex-reset-windows](https://github.com/Ancho5515/codex-reset-windows)（自研） | Codex Desktop 的 Windows 对话续作工具，支持限额中断后的自动重试及后台恢复选定对话。 | 与 Magpie 配合使用；待 Magpie 原生支持限额中断后的自动续作功能后，将从软件栈中移除。 |
| [水杉输入法](https://github.com/metasequoiaime/msime) | 开源跨平台输入法，支持拼音输入、候选词翻译、个人词库及多设备同步。 | 使用 Rust 版本（Windows 预览版），替代自研 pinyin-gloss，实现输入过程中的英文释义辅助。 [推荐词库及导入说明](#水杉输入法词库) |

## 安全与桌面效率

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [Windhawk](https://windhawk.net/) | Windows 和应用程序的 Mod 平台。 | 使用离线版安装器自带的便携模式安装；按需启用自研 Sidebar 的 Notepad4 内嵌侧栏、资源管理器多窗格、mpv.net 播放列表侧栏，以及农历与节假日日历。 [插件及安装说明](#windhawk-插件) |
| [Bitwarden](https://bitwarden.com/download/) | 开源密码管理器，支持加密保管、密码生成、自动填充及跨设备同步。 | 集中管理账户凭据，使用独立强主密码及多因素认证是建议的安全实践。 |
| [Snipaste](https://www.snipaste.com/download.html) | 截图、标注和屏幕贴图工具。 | 用于快速截图、信息标记及将参考内容固定在桌面。 |
| [Ditto](https://github.com/sabrogden/Ditto) | Windows 剪贴板历史管理工具，支持历史记录搜索和重复粘贴。 | 用于提高文本复制、资料整理和重复输入的效率。 |
| [Listary](https://www.listary.com/download) | 轻量级 Windows 文件搜索与快捷启动工具，支持独立文件索引、拼音搜索及文件对话框集成。 | 用于快速查找文件、启动应用，以及通过 Quick Switch 自动同步资源管理器与文件选择对话框的目录。搭配自研 [Sidebar](#windhawk-插件) 的资源管理器多窗格，快速切换可跟随活动窗格（Listary 6.3.6.99 已验收）。闭源软件，因其综合使用体验暂予保留。 |
| [7-Zip](https://www.7-zip.org/download.html) | 开源文件压缩与解压工具，支持 7z、ZIP 等格式。 | 用于日常文件打包、压缩与解压。 |

## 图像浏览与分析

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [QuickView](https://github.com/justnullname/QuickView) | 基于 Direct2D 和 C++ 的轻量级开源 Windows 图像浏览工具，支持 GPU 加速。 | 日常普通图片浏览。 |
| [ImageJ](https://imagej.net/ij/download.html) | 科学图像处理工具，支持 16 位灰度图像、像素值查看及基础测量。 | 部署于现场电脑，主要用于查看相机采集的 16 位图像及快速检查像素数据。 |
| [Fiji](https://imagej.net/software/fiji/downloads) | 基于 ImageJ 的科学图像处理发行版，集成丰富的分析插件。 | 部署于研发电脑，用于相机 16 位图像的深入分析、区域统计、图像处理及算法验证。 |

## 音视频播放

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [mpv.net](https://github.com/mpvnet-player/mpv.net) | 基于 mpv 的开源 Windows 视频播放器，提供图形界面与丰富的播放配置。 | 用于日常本地音视频播放，作为 PotPlayer 的轻量化开源替代方案。搭配自研 [Sidebar](#windhawk-插件) 的 mpv.net 播放列表侧栏，支持右侧内嵌列表、搜索、文件夹递归添加及 F8 展开或收起。 |

## 游戏与性能监控

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards)（小飞机） + [RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) | 监控游戏帧率、CPU、GPU 和内存，并在游戏内显示实时读数。 | 游戏内布局见[小飞机 HUD 配置与导入](#小飞机-hud-配置与导入)。 |

## 维护说明

- 本仓库仅记录实际使用的软件及配套工具，不以收录数量为目标。
- 软件更换、停用或新增时，通过 Git 提交保留变更历史。
- 本机安装包、便携发布包和配套依赖存放在 `installers/`，包文件及依赖由 Git 忽略；[清单](installers/清单.md) 和 [SHA-256 校验文档](installers/SHA256SUMS.txt) 纳入版本管理。
- 自研工具单独标识；尚未明确的项目地址、版本和实现状态不作推断。
- 不在仓库中存放密码、访问令牌、代理订阅地址等敏感配置。

## 附录

### Oh My Posh 与 PowerShell 模块

- Oh My Posh 主题配置见 [`onehalf.minimal.omp.json`](installers/dependencies/PowerShell/onehalf.minimal.omp.json)。

### 水杉输入法词库

保留水杉原生基础词库，仅推荐以下与日常研发、软件开发、数学算法及股票研究相关的扩展词库。原生词库已整合雾凇、万象的相关数据，无需重复导入完整通用词库。

#### 推荐扩展词库

| 词库 | 用途 |
| --- | --- |
| [水杉 AI 与机器学习词库](https://github.com/metasequoiaime/msime-dictionary/tree/main/packs/ai_ml) | AI、大模型及机器学习术语。 |
| [水杉编程词库](https://github.com/metasequoiaime/msime-dictionary/tree/main/packs/programming) | 编程与软件开发术语。 |
| [A 股股票名称词库](https://pinyin.sogou.com/dict/detail/index/176291) | 股票名称。 |
| [股票金融词汇](https://pinyin.sogou.com/dict/detail/index/104671) | 股票、基金及投资术语。 |
| [数学词汇大全](https://pinyin.sogou.com/dict/detail/index/15202) | 数学、统计及算法术语。 |
| [电学电子词汇](https://pinyin.sogou.com/dict/detail/index/625) | 电子工程及 LED 相关术语。 |

#### 导入与维护

- 优先通过[水杉官方词库仓库](https://github.com/metasequoiaime/msime-dictionary)获取原生适配的 AI 与编程词库。
- 搜狗细胞词库（`.scel`）可使用[深蓝词库转换](https://github.com/studyzy/imewlconverter)转换为当前水杉版本支持的文本格式。
- 导入前备份个人词库，按词语及拼音去重，优先保留原生词频；按领域分别导入，超过当前版本的导入限制时分批处理。
- Rust 预览版的实际导入格式、容量限制与重复词条处理规则以安装版本为准；上述词库尚未逐一进行兼容性测试。

### Windhawk 插件

| 插件 | 用途 | 来源 |
| --- | --- | --- |
| [Sidebar · Notepad4 内嵌侧栏](https://github.com/Ancho5515/sidebar)（自研） | 多文档标签、新建与关闭文档、完整路径显示、双击标签定位文件、实时 Markdown 预览（含表格、代码块及 Mermaid）。 | [单文件源码](https://github.com/Ancho5515/sidebar/blob/master/notepad4-embedded-sidebar.wh.cpp) |
| [Sidebar · 资源管理器多窗格](https://github.com/Ancho5515/sidebar)（自研） | 在原生 Explorer 内嵌左右双窗格、上下双窗格和四窗格，支持独立导航、共享目录树、跨窗格文件操作、工作区恢复及 Listary Quick Switch 跟随活动窗格。作为 Q-Dir 多窗格工作流的替代方案，无需另行启动文件管理器。 | [单文件源码](https://github.com/Ancho5515/sidebar/blob/master/explorer-multipane.wh.cpp) · [安装与使用](https://github.com/Ancho5515/sidebar/blob/master/docs/explorer-multipane.md) |
| [Sidebar · mpv.net 播放列表侧栏](https://github.com/Ancho5515/sidebar)（自研） | 右侧内嵌播放列表，支持 F8 切换、拖动调宽、搜索、文件及文件夹拖放、递归添加音视频、条目操作、当前项自动定位及已播放条目的总时长显示。普通窗口优先扩宽保留视频区域，全屏自动隐藏；直接使用进程内 libmpv，事件驱动更新列表，无需额外脚本或 IPC 配置。 | [单文件源码](https://github.com/Ancho5515/sidebar/blob/master/mpvnet-sidebar.wh.cpp) · [安装与使用](https://github.com/Ancho5515/sidebar/blob/master/docs/mpvnet-sidebar.md) |
| 农历与节假日日历（Lunar & Holiday Calendar） | 在 Windows 日历中标记节假日和补班。 | [Windhawk 模组源码 · dcsmf](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/chinese-holiday-calendar.wh.cpp) |

[Sidebar 项目首页](https://github.com/Ancho5515/sidebar/blob/master/README.md)包含三个独立 Mod，可按需安装、更新和启停：

- `notepad4-embedded-sidebar`：将单文件源码导入 Windhawk，按实际 Notepad4 路径修改 `@include`，编译启用。
- `explorer-multipane`：将单文件源码导入 Windhawk，目标进程为 `explorer.exe`，编译启用后在资源管理器按 `Alt+空格` →「多窗格」切换布局；默认保持原生单窗格。需要 Listary 快速切换跟随活动窗格时使用 v0.3.4 或更新版本。
- `mpvnet-sidebar`：将单文件源码导入 Windhawk，目标进程为 `mpvnet.exe`（x64），编译启用后启动 mpv.net；按 `F8` 展开或收起侧栏。使用进程内 libmpv，无需另装脚本、复制依赖或配置 IPC。v0.2.0 已有独立桌面实机验收记录；真实桌面鼠标拖放、复制路径与资源管理器定位、不同主题及 DPI 仍待补验。

如果 Windhawk 全局排除列表为 `*`，将对应宿主进程加入包含列表。具体功能、安装方法、兼容性与已知限制以 Sidebar 各 Mod 说明文档为准。

本地依赖的归档与更新步骤见[安装包清单](installers/清单.md#依赖与插件)。

### 小飞机 HUD 配置与导入

下载 [Ancho-HUD-Portable.ovx](appendix/msi-afterburner/Ancho-HUD-Portable.ovx)。这是 RTSS OverlayEditor 的导入包，包含顶部居中的单行布局、中文字形和竖线分隔符。各栏宽度固定，显存和内存以「已用量 / 总量 GB」显示，总量从目标电脑读取。

1. 在目标电脑启动 MSI Afterburner 和 RTSS。
2. 在 RTSS 点 **Setup → Plugins**，勾选 **OverlayEditor.dll**，再双击它打开编辑器。
3. 在编辑器点 **Layouts → Import**，选择下载的 `.ovx` 文件。可用 RTSS 自带的 DesktopOverlayHost 预览；预览中的 FPS 是该窗口自己的帧率。

CPU 读数来自 MSI Afterburner，GPU 和内存读数来自 RTSS。双显卡电脑若默认读到核显，在 **Data Sources** 中把 GPU 温度、占用率、显存已用量和显存总量统一选到同一块独显。
