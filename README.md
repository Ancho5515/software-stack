# Software Stack · 个人软件栈

记录个人日常工作、开发与生活中使用的软件，以及为完善现有工作流而自行开发的辅助工具。

以轻量、高效、稳定、易维护为选择原则，优先考虑开源软件，并根据实际使用需求持续调整。

## 开发与命令行

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [Git](https://git-scm.com/install/windows) | 分布式版本控制工具，用于管理代码、文档及项目变更历史。 | 日常项目版本管理，与 GitHub 配合使用。 |
| [PowerShell](https://github.com/PowerShell/PowerShell) + [Oh My Posh](https://github.com/JanDeDobbeleer/oh-my-posh) | 命令行与脚本自动化环境，搭配可定制的终端提示符。 | PowerShell 负责命令执行和自动化，Oh My Posh 用于展示 Git 状态、路径等上下文信息。 |
| [WinMerge](https://winmerge.org/downloads/) | 开源文件与目录比较、差异分析及合并工具。 | 用于代码、配置文件和目录差异检查，可作为 Beyond Compare 的替代方案。 |

### Oh My Posh 与 PowerShell 模块

- Oh My Posh 使用 `onehalf.minimal.omp.json` 主题。主题通过 `session`、`path`、`git` 和 `status` 内置段显示用户与主机名、当前路径、Git 分支与工作区状态，以及上一条命令的退出状态。
- PowerShell 启动时加载 [posh-vcpkg](https://github.com/microsoft/vcpkg/tree/master/scripts/posh-vcpkg)，为 `vcpkg` 提供命令补全。[PSReadLine](https://www.powershellgallery.com/packages/PSReadLine) 配置了历史命令预测及补全、撤销和历史搜索快捷键。
- 用户模块目录另装有 [posh-git](https://www.powershellgallery.com/packages/posh-git)，可按需导入。

## 文本编辑与文档

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [Notepad4](https://github.com/zufuliu/notepad4) | 轻量级 Windows 文本及代码编辑器，支持语法高亮、编码转换和文本搜索。 | 侧重启动速度、资源占用及大文件编辑。搭配 Windhawk 的 Notepad4 内嵌侧栏使用。 |

## 网络与下载

| 软件 | 简介 | 使用备注 |
| --- | --- | --- |
| [FluxDown](https://github.com/zerx-lab/FluxDown) | 基于 Rust 的多协议下载管理器，支持并行下载、断点续传及浏览器扩展集成。 | 作为 IDM 的替代选择，重点关注浏览器下载接管与网页媒体嗅探能力。 |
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
| [Windhawk](https://windhawk.net/) | Windows 和应用程序的 Mod 平台。 | 本机使用便携版。 [已启用的插件及来源](#windhawk-插件) |
| [Bitwarden](https://bitwarden.com/download/) | 开源密码管理器，支持加密保管、密码生成、自动填充及跨设备同步。 | 集中管理账户凭据，使用独立强主密码及多因素认证是建议的安全实践。 |
| [Snipaste](https://www.snipaste.com/download.html) | 截图、标注和屏幕贴图工具。 | 用于快速截图、信息标记及将参考内容固定在桌面。 |
| [Ditto](https://github.com/sabrogden/Ditto) | Windows 剪贴板历史管理工具，支持历史记录搜索和重复粘贴。 | 用于提高文本复制、资料整理和重复输入的效率。 |
| [Listary](https://www.listary.com/download) | 轻量级 Windows 文件搜索与快捷启动工具，支持独立文件索引、拼音搜索及文件对话框集成。 | 用于快速查找文件、启动应用，以及通过 Quick Switch 自动同步资源管理器与文件选择对话框的目录。闭源软件，因其综合使用体验暂予保留。 |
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
| [mpv.net](https://github.com/mpvnet-player/mpv.net) | 基于 mpv 的开源 Windows 视频播放器，提供图形界面与丰富的播放配置。 | 用于日常本地音视频播放，作为 PotPlayer 的轻量化开源替代方案。 |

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

### 水杉输入法词库

以下为可按需选用的第三方及官方扩展词库，优先保留原生基础词库，补充缺失的日常词汇和专业术语。

#### 通用词库

| 词库 | 用途 |
| --- | --- |
| [白霜拼音](https://github.com/gaboolic/rime-frost)（[发布页](https://github.com/gaboolic/rime-frost/releases/latest)） | 优先参考其通用词汇及词频数据。 |
| [万象拼音词库数据](https://github.com/amzxyz/rime-wanxiang-data) | 通用词汇、多音字及词频优化参考。 |
| [雾凇拼音](https://github.com/iDvel/rime-ice) | 通用拼音词库；注意与水杉原生词库重复。 |
| [清华开放中文词库 THUOCL](https://github.com/thunlp/THUOCL) | 按领域补充中文词汇。 |
| [Lexicon](https://github.com/skrik2/lexicon) | 补充通用词汇及网络用语。 |

#### 专业词库

| 词库 | 用途 |
| --- | --- |
| [水杉 AI 与机器学习词库](https://github.com/metasequoiaime/msime-dictionary/tree/main/packs/ai_ml) | AI、大模型及机器学习术语。 |
| [水杉编程词库](https://github.com/metasequoiaime/msime-dictionary/tree/main/packs/programming) | 编程与软件开发术语。 |
| [A 股股票名称词库](https://pinyin.sogou.com/dict/detail/index/176291) | 股票名称。 |
| [网络流行新词](https://pinyin.sogou.com/dict/detail/index/4) | 日常聊天及网络热词。 |
| [股票金融词汇](https://pinyin.sogou.com/dict/detail/index/104671) | 股票、基金及投资术语。 |
| [数学词汇大全](https://pinyin.sogou.com/dict/detail/index/15202) | 数学、统计及算法术语。 |
| [计算机专业词库](https://pinyin.sogou.com/dict/cate/index/97) | 计算机软硬件相关词汇。 |
| [电学电子词汇](https://pinyin.sogou.com/dict/detail/index/625) | 电子工程及 LED 相关术语。 |

#### 导入与维护

- [水杉官方词库仓库](https://github.com/metasequoiaime/msime-dictionary)：优先选用原生适配的扩展词库。
- [深蓝词库转换](https://github.com/studyzy/imewlconverter)：用于将搜狗细胞词库（`.scel`）等转换为兼容的文本词库格式。
- Rust 预览版的导入格式及覆盖规则需以实际版本为准。导入前备份个人词库，按需去重；不要直接假定导入重复词条可以覆盖原有词频。
- 上述链接为候选词库来源，不代表已经导入或完成兼容性测试。

### Windhawk 插件

| 插件 | 用途 | 来源 |
| --- | --- | --- |
| Notepad4 内嵌侧栏（自研） | 在 Notepad4 窗口内切换文档和预览 Markdown。 | [插件仓库](https://github.com/Ancho5515/notepad4-sidebar) |
| 农历与节假日日历（Lunar & Holiday Calendar） | 在 Windows 日历中标记节假日和补班。 | [Windhawk 模组源码 · dcsmf](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/chinese-holiday-calendar.wh.cpp) |

侧栏插件的按需下载及更新步骤见[安装包清单](installers/清单.md#依赖与插件)。

### 小飞机 HUD 配置与导入

下载 [Ancho-HUD-Portable.ovx](appendix/msi-afterburner/Ancho-HUD-Portable.ovx)。这是 RTSS OverlayEditor 的导入包，包含顶部居中的单行布局、中文字形和竖线分隔符。各栏宽度固定，显存和内存以「已用量 / 总量 GB」显示，总量从目标电脑读取。

1. 在目标电脑启动 MSI Afterburner 和 RTSS。
2. 在 RTSS 点 **Setup → Plugins**，勾选 **OverlayEditor.dll**，再双击它打开编辑器。
3. 在编辑器点 **Layouts → Import**，选择下载的 `.ovx` 文件。可用 RTSS 自带的 DesktopOverlayHost 预览；预览中的 FPS 是该窗口自己的帧率。

CPU 读数来自 MSI Afterburner，GPU 和内存读数来自 RTSS。双显卡电脑若默认读到核显，在 **Data Sources** 中把 GPU 温度、占用率、显存已用量和显存总量统一选到同一块独显。
