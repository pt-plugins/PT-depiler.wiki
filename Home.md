PT-depiler 是一个基于 **Manifest v3** 的浏览器扩展（Web Extension），用于提升 PT（Private Tracker）站点的使用效率：把分散在几十上百个站点上的搜索、种子下载、账号数据管理和下载器操作，收敛到同一个界面里完成。

本项目是 [PT-Plugin-Plus](https://github.com/pt-plugins/PT-Plugin-Plus) 的**完整重构**，而不是简单移植。两者数据格式不兼容：PT-depiler 仅支持**已适配站点**的 PTPP 历史用户数据迁移，请勿直接导入 PT-Plugin-Plus 或 PT 助手的配置文件。

| | |
|:--|:--|
| 仓库 | <https://github.com/pt-plugins/PT-depiler> |
| 站点实时状态 | <https://pt-plugins.github.io/monitor/> |
| 更新日志 | [Releases](https://github.com/pt-plugins/PT-depiler/releases)（v0.0.6 起；0.0.5 及更早见 [CHANGELOG.md](https://github.com/pt-plugins/PT-depiler/blob/master/CHANGELOG.md)） |
| 隐私权保护政策 | [privacy-statement.md](https://github.com/pt-plugins/PT-depiler/blob/master/privacy-statement.md) |
| 问题反馈 | <https://github.com/pt-plugins/PT-depiler/issues/new/choose> |

## 能做什么

![我的数据页面](images/overview-mydata.png)

> [!NOTE]
> 本 Wiki 的界面截图取自开发版构建，其中的站点、下载器、媒体服务器与用户数据**全部是演示用的虚构数据**，不含任何真实账号、passkey 或站点 Cookie。

> [!NOTE]
> 部分内容整理自项目的 Issue 与 Discussion——例如 [discussion #133](https://github.com/pt-plugins/PT-depiler/discussions/133) 的商店上架与版本更新机制、[discussion #316](https://github.com/pt-plugins/PT-depiler/discussions/316) 的 PTPP 迁移常见问题，以及若干被反复问到的 Issue。这些段落末尾都标了出处，方便回溯原始讨论。

| 能力 | 说明 | 详细文档 |
|:--|:--|:--|
| 多站点聚合搜索 | 一次输入，同时检索多个 PT 站点并合并结果；支持按站点分类、自定义搜索方案与结果过滤 | [搜索](/pt-plugins/PT-depiler/wiki/使用指引-搜索) |
| 站点适配 | 内置数百个站点定义，覆盖 NexusPHP、Unit3D、Gazelle、GazelleJSONAPI、AvistazNetwork、Luminance、Rartracker、TCG 等架构 | [支持站点列表](/pt-plugins/PT-depiler/wiki/使用指引-支持站点列表) |
| 下载器集成 | 对接 qBittorrent、Transmission、Deluge、ruTorrent、Flood、uTorrent、Synology Download Station、Aria2；可按站点分流到不同下载器与保存路径 | [下载器与下载管理](/pt-plugins/PT-depiler/wiki/使用指引-下载器与下载管理) |
| 下载历史与辅种 | 记录每次推送到下载器的种子，并把同一份数据在多个站点归组做辅种 | [下载器与下载管理](/pt-plugins/PT-depiler/wiki/使用指引-下载器与下载管理) |
| 用户信息管理 | 集中刷新各站点上传量、分享率、魔力值、等级与升级要求，附带统计图表与历史时间线 | [我的数据](/pt-plugins/PT-depiler/wiki/使用指引-我的数据) |
| 媒体服务器 | 对接 Jellyfin、Emby、Plex、飞牛（fnos），查看媒体库与条目详情 | [媒体服务器](/pt-plugins/PT-depiler/wiki/使用指引-媒体服务器) |
| 备份与恢复 | 支持 WebDAV、Gist、CookieCloud、Google Drive、DropBox、OneDrive(OWSS)、S3、Backblaze B2，可定时自动备份 | [备份与恢复](/pt-plugins/PT-depiler/wiki/使用指引-备份与恢复) |
| 地址栏快捷搜索 | 在浏览器地址栏输入 `ptd` 后按 <kbd>Tab</kbd>（或空格）直接搜索 | [搜索](/pt-plugins/PT-depiler/wiki/使用指引-搜索) |
| 社交数据关联 | 通过豆瓣、Bangumi、IMDb、TMDb、TVmaze、AniDB 的 ID 精确定位种子 | [高级搜索词](/pt-plugins/PT-depiler/wiki/使用指引-高级搜索词) |
| 页面内浮层 | 在 PT 站点页面上直接发起搜索、批量下载与社交信息解析 | [站点管理](/pt-plugins/PT-depiler/wiki/使用指引-站点管理) |

> [!NOTE]
> PT-depiler 不含任何统计、埋点或遥测代码。所有数据默认只保存在本机浏览器中，详见 [使用指引-隐私与数据安全](/pt-plugins/PT-depiler/wiki/使用指引-隐私与数据安全)。

## 从这里开始

第一次使用，按这个顺序读：

1. [使用指引-安装与更新](/pt-plugins/PT-depiler/wiki/使用指引-安装与更新) —— 选一种安装方式（扩展商店 / Release 产物 / 从源码构建），并了解从 PT-Plugin-Plus 迁移的入口。
2. [使用指引-快速上手](/pt-plugins/PT-depiler/wiki/使用指引-快速上手) —— 用最短路径跑通「添加站点 → 配置下载器 → 搜索 → 推送下载」。
3. [使用指引-站点管理](/pt-plugins/PT-depiler/wiki/使用指引-站点管理) 与 [使用指引-下载器与下载管理](/pt-plugins/PT-depiler/wiki/使用指引-下载器与下载管理) —— 把常用站点和下载器配好。
4. [使用指引-搜索](/pt-plugins/PT-depiler/wiki/使用指引-搜索)、[使用指引-搜索方案](/pt-plugins/PT-depiler/wiki/使用指引-搜索方案) 与 [使用指引-高级搜索词](/pt-plugins/PT-depiler/wiki/使用指引-高级搜索词) —— 掌握搜索入口、方案编排、结果过滤与高级检索语法。
5. 想一次性看完整用法，跳到 [使用指引-实战教程](/pt-plugins/PT-depiler/wiki/使用指引-实战教程)。

想先知道它是怎么工作的，看 [工作原理图](/pt-plugins/PT-depiler/wiki/工作原理图)。

## 文档索引

### 使用指引

面向普通用户，讲「怎么装、怎么配、怎么用」。

| 页面 | 内容 |
|:--|:--|
| [使用指引-安装与更新](/pt-plugins/PT-depiler/wiki/使用指引-安装与更新) | 各渠道安装、更新、卸载、从 PTPP 迁移 |
| [使用指引-快速上手](/pt-plugins/PT-depiler/wiki/使用指引-快速上手) | 首次使用的最小可用路径与界面总览 |
| [使用指引-站点管理](/pt-plugins/PT-depiler/wiki/使用指引-站点管理) | 站点列表、一键导入、编辑站点、用户信息刷新、等级要求 |
| [使用指引-支持站点列表](/pt-plugins/PT-depiler/wiki/使用指引-支持站点列表) | 到监控页查看站点清单与实时可用性；如何确认某站是否被收录 |
| [使用指引-搜索](/pt-plugins/PT-depiler/wiki/使用指引-搜索) | 搜索入口、结果过滤、批量操作、搜索结果快照 |
| [使用指引-搜索方案](/pt-plugins/PT-depiler/wiki/使用指引-搜索方案) | 搜索方案的建法、编辑对话框、站点分类与请求配置 |
| [使用指引-高级搜索词](/pt-plugins/PT-depiler/wiki/使用指引-高级搜索词) | `${关键字}\|${ID}` 语法与全部支持的社交数据源 |
| [使用指引-种子收藏](/pt-plugins/PT-depiler/wiki/使用指引-种子收藏) | 给单个种子打书签、按分类整理，等到站免时集中推送 |
| [使用指引-下载器与下载管理](/pt-plugins/PT-depiler/wiki/使用指引-下载器与下载管理) | 下载器配置、推送流程、我的下载器、下载历史、辅种任务 |
| [使用指引-我的数据](/pt-plugins/PT-depiler/wiki/使用指引-我的数据) | 用户数据刷新、字段含义、统计图表与历史时间线 |
| [使用指引-媒体服务器](/pt-plugins/PT-depiler/wiki/使用指引-媒体服务器) | 媒体服务器接入与媒体库查看 |
| [使用指引-备份与恢复](/pt-plugins/PT-depiler/wiki/使用指引-备份与恢复) | 各备份后端配置、手动/自动备份、恢复与本地导入导出 |
| [使用指引-设置项说明](/pt-plugins/PT-depiler/wiki/使用指引-设置项说明) | 常规设置中每一个选项的含义与默认值 |
| [使用指引-实战教程](/pt-plugins/PT-depiler/wiki/使用指引-实战教程) | 按场景串起来的端到端用法 |
| [使用指引-疑难排查](/pt-plugins/PT-depiler/wiki/使用指引-疑难排查) | 按故障现象定位问题 |
| [使用指引-常见问题](/pt-plugins/PT-depiler/wiki/使用指引-常见问题) | 搜索、登录、下载、数据、兼容性等高频问题 |
| [使用指引-申请新增站点](/pt-plugins/PT-depiler/wiki/使用指引-申请新增站点) | 提交站点适配请求的正确姿势 |
| [使用指引-隐私与数据安全](/pt-plugins/PT-depiler/wiki/使用指引-隐私与数据安全) | 数据存放位置、申请的权限及用途、对外请求清单 |

### 开发指引

面向二次开发者与站点定义贡献者。

| 页面 | 内容 |
|:--|:--|
| [开发指引-基本约定及参考](/pt-plugins/PT-depiler/wiki/开发指引-基本约定及参考) | 目录结构、命名与代码风格约定、参考文档索引 |
| [开发指引-架构总览](/pt-plugins/PT-depiler/wiki/开发指引-架构总览) | 四大运行时上下文、消息通信、模块划分、数据流 |
| [开发指引-构建与发布](/pt-plugins/PT-depiler/wiki/开发指引-构建与发布) | 环境准备、npm scripts、Manifest 生成、静态校验、CI 与发布 |
| [开发指引-站点定义](/pt-plugins/PT-depiler/wiki/开发指引-站点定义) | `siteMetadata` 字段、schema 选取、选择器与过滤器、覆写方法、提交前检查清单 |
| [开发指引-数据存储与状态](/pt-plugins/PT-depiler/wiki/开发指引-数据存储与状态) | 各存储介质的分工、配置结构、IndexedDB 表结构、Pinia 持久化 |
| [开发指引-调试信息页](/pt-plugins/PT-depiler/wiki/开发指引-调试信息页) | 调试信息页的全部面板、输出 Pinia 与实例、破坏性重置入口 |
| [开发指引-调试网络请求](/pt-plugins/PT-depiler/wiki/开发指引-调试网络请求) | 打开 offscreen 文档的 DevTools、抓 request/response、cURL 与 HAR |

### 通用

| 页面 | 内容 |
|:--|:--|
| [工作原理图](/pt-plugins/PT-depiler/wiki/工作原理图) | 用图说明扩展各组成部分之间发生了什么 |

## 获取帮助与参与贡献

- **提问与报错**：请使用 [Issue 模板](https://github.com/pt-plugins/PT-depiler/issues/new/choose)。
  其中「站点适配」与「站点问题反馈」用于站点解析问题，「Bug 反馈」用于功能缺陷，「功能请求」用于新功能建议。
  Issue 仅用于报告错误、提出改进建议或请求新功能，**一般性使用问题请先查阅本 Wiki 与 [使用指引-常见问题](/pt-plugins/PT-depiler/wiki/使用指引-常见问题)**。
- **站点的实时可用情况**：请看 [PT Site Status 监控页](https://pt-plugins.github.io/monitor/)，不要以 Wiki 内容为准。
- **贡献代码**：请先阅读 [行为准则](https://github.com/pt-plugins/PT-depiler/blob/master/CODE_OF_CONDUCT.md)，再从 [开发指引-基本约定及参考](/pt-plugins/PT-depiler/wiki/开发指引-基本约定及参考) 开始。
  标注为 `help wanted` 的 [Issue 列表](https://github.com/pt-plugins/PT-depiler/labels/%22help%20wanted%22) 是不错的起点。
- **贡献站点定义**：见 [开发指引-站点定义](/pt-plugins/PT-depiler/wiki/开发指引-站点定义) 的提交前检查清单。
- **交流**：项目 [Telegram 群组](https://t.me/joinchat/NZ9NCxPKXyby8f35rn_QTw)。

## 致谢

PT-depiler 的站点解析设计参考了 [Jackett](https://github.com/Jackett/Jackett) 的组织方式，站点定义与功能设计大量继承自 [PT-Plugin-Plus](https://github.com/pt-plugins/PT-Plugin-Plus)。

## 相关页面

- [使用指引-安装与更新](/pt-plugins/PT-depiler/wiki/使用指引-安装与更新)
- [使用指引-快速上手](/pt-plugins/PT-depiler/wiki/使用指引-快速上手)
- [使用指引-疑难排查](/pt-plugins/PT-depiler/wiki/使用指引-疑难排查)
- [工作原理图](/pt-plugins/PT-depiler/wiki/工作原理图)
- [开发指引-架构总览](/pt-plugins/PT-depiler/wiki/开发指引-架构总览)
