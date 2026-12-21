<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>为计算化学家设计的 SSH 软件</strong><br>SSH software designed for computational chemists.</p>
<p align="center"><a href="./GUIDE.md">中文使用指南</a> · <a href="./README.en.md">English</a> · <a href="./GUIDE.en.md">User guide</a></p>

ResearchSSH 是一款面向科研集群的 SSH 客户端。在同一个窗口里，你可以**查看可用队列与计算资源**、**用曲线跟踪单个任务的计算进度**，也可以**快速上传输入文件、下载计算结果**。

**v1.9.0** · 简体中文界面 · 免费下载使用

| 系统 | 下载 | 校验 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows 安装包](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-Setup-1.9.0-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-Setup-1.9.0-x64.exe.sha256) |
| macOS 13 及以上 · Apple 芯片 | [Mac 版 arm64](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-1.9.0-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-1.9.0-mac-arm64.zip.sha256) |
| macOS 13 及以上 · Intel 处理器 | [Mac 版 x64](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-1.9.0-mac-x64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.0/ResearchSSH-1.9.0-mac-x64.zip.sha256) |

**已有用户**可在「设置 → 检查更新」获取安装包。v1.7.12 请从上表手动下载。安装前保存工作、等待传输结束并完全退出旧版。Windows 用户需从系统托盘退出。

在 Mac 上，打开苹果菜单 →「关于本机」查看芯片或处理器。Mac 版仅使用临时签名（ad hoc），未使用 Developer ID 签名，也未经 Apple 公证。首次打开前请阅读[安装与校验说明](./GUIDE.md#1-安装与升级)。

## v1.9.0 · 同时使用多个集群

- **导入和连接**　从 `.ssh/config` 批量导入服务器，设置共享私钥。点击「连接组」依次打开终端，每台服务器分别保留浏览目录。
- **切换终端**　`Ctrl+Tab` 前进，`Ctrl+Shift+Tab` 后退，按标签排列顺序循环切换。
- **设置网络**　右键组名可指定本地网卡或已登录的 VPN 网卡。单台服务器可另设出口、代理或 SSH 跳板。
- **迁移配置**　在设置中导出 `Research.json`。Windows 用户还可以在文件管理器中用 WinSCP 打开当前目录。

详见[连接与网络设置](./GUIDE.md#2-连接集群)和[终端快捷键](./GUIDE.md#终端与分屏)。

## 提交前，看看哪个队列有空位

点「全部服务器」对比多个集群，再点服务器名查看 Slurm 分区或 LSF 队列。每个队列都列出开放状态、空闲节点、每节点核数和可用的 CPU、GPU。点队列名就能查看其中的作业。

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

图中的 Pt(111) · CO 已完成 25 个离子步，最大力从 0.864 降到 0.042 eV/Å，仍高于 0.03 eV/Å 的目标。最近一个电子步耗时 3.42 秒。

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
