<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>为计算化学家设计的 SSH 软件</strong><br>SSH software designed for computational chemists.</p>
<p align="center"><a href="./GUIDE.md">中文使用指南</a> · <a href="./README.md">English</a> · <a href="./GUIDE.en.md">User guide</a></p>

ResearchSSH 是一款面向科研集群的 SSH 客户端。在同一个窗口里，你可以**查看可用队列与计算资源**、**用曲线跟踪单个任务的计算进度**，也可以**快速上传输入文件、下载计算结果**。

**v1.12.0** · 简体中文 / English · 免费下载使用

| 系统 | 下载 | 校验 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows 安装包](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-Setup-1.12.0-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-Setup-1.12.0-x64.exe.sha256) |
| macOS 13 及以上 · Apple 芯片 | [Mac 版 arm64](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-1.12.0-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-1.12.0-mac-arm64.zip.sha256) |

**已有用户**可在「设置 → 软件更新 → 检查更新」获取安装包。v1.7.12 请从上表手动下载。安装前保存工作、等待传输结束并完全退出旧版。Windows 用户需从系统托盘退出。

Mac 版适用于 Apple 芯片。通过苹果菜单 →「关于本机」核对芯片型号。Mac 版仅使用临时签名（ad hoc），未使用 Developer ID 签名，也未经 Apple 公证。本版 Mac 包已通过静态检查，尚未在 Mac 真机验证。首次打开前请阅读[安装与校验说明](./GUIDE.md#1-安装与升级)。

## v1.12.0 · 本次更新

- **中英文即时切换（贡献者：maoxl123）**　在「设置 → 外观 → 语言」选择简体中文、English 或跟随系统。切换时保留终端连接和编辑草稿。Windows 安装向导可独立选择语言。
- **批量管理监控（贡献者：maoxl123）**　可同时选择多个作业或整组加入监控。批量移除监控记录时保留服务器上的作业及文件。
- **文件框选（贡献者：maoxl123）**　在文件列表中按住鼠标左键拖动，一次选中多个文件和文件夹。
- **修复作业复选框灰显（贡献者：maoxl123）**　Notion 中的服务器名称与本机不同时，作业号、提交分钟和工作目录能唯一匹配的作业也可正常勾选。

[查看发布说明和下载](https://github.com/maoxl123/ResearchSSH/releases/tag/v1.12.0)

<details>
<summary>往期更新与贡献者 · v1.11.0</summary>

- **保护未保存的修改（贡献者：maoxl123）**　退出前可将编辑内容保存到远程或另存到本机。遇到远程文件冲突时保留草稿，方便核对。
- **任务与曲线同屏（贡献者：maoxl123）**　缩小窗口或打开文件管理器时，仍能对照作业号、状态和进度曲线。VASP 任务可直接查看最大力与电子步用时。
- **放大最近几步（贡献者：maoxl123）**　在 VASP 曲线上切换「全程」和「最近 5 步」，用方向键逐点查看与阈值的差距，按 `Enter` 打开数值表。
- **键盘与辅助功能（贡献者：maoxl123）**　界面文字可单独放大到 200%。新增终端读屏选项、输出回看、快捷键帮助和 Mac 菜单。
- **查看节点配置（贡献者：maoxl123）**　在资源页按队列查看 CPU 型号、插槽和每插槽核数，核对 GPU 与海光 DCU 的型号和可用量。缺失的型号可在本机补充。

[查看自 v1.9.1 以来的全部更新](https://github.com/maoxl123/ResearchSSH/releases/tag/v1.11.0)

</details>

<details>
<summary>往期功能与贡献者 · v1.9</summary>

- **快速切换终端（贡献者：maoxl123）**　按 `Ctrl+Tab` 前进，按 `Ctrl+Shift+Tab` 后退，按标签顺序循环切换。Mac 同样使用 Control 键。
- **一键连接整组服务器（贡献者：Alreschia）**　点击「连接组」依次打开终端。切换终端时，文件管理器会恢复每台服务器的浏览目录。
- **按组选择网络出口（贡献者：maoxl123）**　右键组名选择本地网卡或已连接的 VPN 网卡，也可为单台服务器指定出口。
- **批量导入与自动认证（贡献者：Alreschia）**　从 `.ssh/config` 批量导入服务器，管理共享私钥，为各台服务器设置代理。
- **迁移工作台配置（贡献者：Alreschia、maoxl123）**　用 `Research.json` 迁移连接、分组出口、监控任务和偏好。

详见[连接与网络设置](./GUIDE.md#2-连接集群)和[终端快捷键](./GUIDE.md#终端与分屏)。

</details>

## 提交前，看看哪个队列有空位

点「全部服务器」对比集群，再点服务器名查看 Slurm 分区或 LSF 队列。先看空闲节点和可用的 CPU、GPU 或 DCU，再展开「节点配置」核对插槽数、每插槽核数和已识别的加速卡型号。点队列名即可查看作业。

下图中，`short` 和 `debug` 都有 64 个可用 CPU。`short` 的空闲资源分布在两台 32 核节点上，`debug` 则有一台完整的 64 核节点。如果算例要求单节点 64 核，这两个队列中只有 `debug` 的节点规格符合要求。

![模拟集群的队列状态、空闲节点及可用 CPU 和 GPU](./images/queues-resources.png)

## 运行中，点开一个任务看进度曲线

「在算」和「排队」统计你有权限查看的作业。「监控」只列出你添加的算例。点任务名即可展开曲线，切换任务时仍能看到其他作业的进度。

| 计算类型 | 可以关注哪些变化 |
| --- | --- |
| VASP | 结构优化时对照最大力与收敛阈值，单点计算时检查电子收敛与每个电子步的用时，分子动力学中跟踪温度和模拟时间。 |
| KMC、eKMC、rKMC | 查看步数、模拟时间与推进速度。日志包含相应字段时，还可跟踪表面结构变化、Pt 跳跃或 CO₂ 反应事件。 |
| GPUMD、NEP | 查看分子动力学的温度、能量和压力，或对照势函数训练时的训练集与测试集误差。 |
| MC / Basin Hopping、批量优化 | 查看搜索步数、能量和接受率，或核对批量优化中收敛、未收敛和失败的结构数。 |

同一作业下的多个目录和数组子任务可以展开查看。计算结束后，可对比多次运行的参数、曲线和结果，导出 CSV。使用 Notion 记录作业的小组还可以[只读同步在算任务](./GUIDE.md#可选的-notion-只读同步)。

![四个 VASP 任务的进度列表，选中作业下方展开最大力曲线](./images/vasp-monitor.png)

图中 Pt(111) · CO 最近一个电子步用了 3.42 秒。第 25 个离子步的最大力为 0.042 eV/Å，比 0.03 eV/Å 的目标**高出 40%**。切换到[最近 5 步](./GUIDE.md#判断-vasp-计算进展)，就能看清最大力是否还在下降。

## 在终端和计算目录之间切换

双击服务器名打开终端。右键标签可左右或上下分屏，一边查看日志，一边处理文件。粘贴多行命令时，可以先在弹窗中编辑，再选择一次粘贴或逐行发送。底栏显示当前 SSH 连接的平均延迟。

- 把本地的 `INCAR`、`POSCAR` 或整个算例文件夹拖进右侧文件管理器，即可**上传到当前远程目录**。
- 点任务行的文件夹图标，选中 `CONTCAR` 和 `OUTCAR` 或整个目录，点**下载**选择保存位置。Windows 还可以直接拖到资源管理器的目标文件夹。
- 在终端切换目录后，点定位图标即可**同步文件管理器路径**。单个大文件支持暂停和校验续传。
- 文件管理器显示精确到秒的修改时间。双击支持的图片、PDF 和 Office 文档可用本机应用查看临时副本，编辑不会自动写回服务器。

![终端和远程文件管理器并排打开同一计算目录](./images/terminal-files.png)

以上界面使用模拟集群和示例算例。SSH 终端、队列查询和 SFTP 文件传输可独立使用。计算软件需由你或所在机构另行提供并取得使用权限。

## 下载与反馈

在[发布页](https://github.com/maoxl123/ResearchSSH/releases/latest)下载对应平台的安装包和同名 `.sha256` 文件。Windows 安装包未签名，可能显示「未知发布者」。Mac 版解压后将 `ResearchSSH.app` 拖入「应用程序」。如果 macOS 拦截，请参考 [Apple 的安全打开指南](https://support.apple.com/zh-cn/102445)，保留系统安全设置。GitHub 自动生成的两个 Source code 压缩包只包含公开文档、图片和第三方声明。

ResearchSSH 可免费下载和使用，项目源码未公开。第三方组件的许可见[第三方声明](./THIRD-PARTY-NOTICES.txt)。

遇到问题可先看[中文指南](./GUIDE.md)，或在 [Issues](https://github.com/maoxl123/ResearchSSH/issues) 提供版本号和复现步骤。请隐去服务器地址、用户名、密钥和未公开的计算数据。
