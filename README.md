<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>为计算化学家设计的SSH软件</strong><br>Software designed for computational chemists.</p>
<p align="center"><a href="https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe"><b>免费下载 Windows 版</b></a> · <a href="./GUIDE.md">中文使用指南</a> · <a href="./README.en.md">English</a> · <a href="./GUIDE.en.md">User guide</a></p>

ResearchSSH 是一款面向科研集群的 Windows SSH 客户端。在同一个窗口里，你可以**查看可用队列与计算资源**、**用曲线跟踪每个 VASP 任务的进度**，也可以**拖放文件快速上传和下载**。

**v1.7.12** · Windows 10 / 11 x64 · 简体中文界面 · 免费下载使用

## 提交前，看看哪个队列有空位

点「全部服务器」对比多个集群，再点服务器名查看 Slurm 分区或 LSF 队列。每个队列都列出开放状态、空闲节点、每节点核数和可用的 CPU、GPU。点队列名就能查看其中的作业。

下图中，`short` 和 `debug` 都有 64 个可用 CPU。`short` 的空闲资源分布在两台 32 核节点上，`debug` 则有一台完整的 64 核节点。如果算例要求单节点 64 核，这两个队列中只有 `debug` 的节点规格符合要求。

![模拟集群的队列状态、空闲节点及可用 CPU 和 GPU](./images/queues-resources.png)

## 运行中，点开一个任务看进度曲线

「在算」和「排队」统计你有权限查看的作业。「监控」只列出你添加的算例。点任务名即可展开曲线，切换任务时仍能看到其他作业的进度。

本版支持 **VASP** 计算可视化。结构优化可以对照最大力曲线和收敛阈值，静态单点可以查看电子收敛和单步耗时，分子动力学可以跟踪温度与模拟时间。计算结束后，还能对比多次运行的参数、曲线和结果，导出 CSV。

![四个 VASP 任务的进度列表，选中作业下方展开最大力曲线](./images/vasp-monitor.png)

图中的 Pt(111) · CO 已完成 25 个离子步，最大力从 0.864 降到 0.042 eV/Å，仍高于 0.03 eV/Å 的目标。最近一个电子步耗时 3.42 秒。

## 传文件，直接拖到目标文件夹

- 把本地的 `INCAR`、`POSCAR` 或整个算例文件夹拖进右侧文件管理器，即可**上传到当前远程目录**。
- 点任务行的文件夹图标，选中 `CONTCAR` 和 `OUTCAR`，**拖到本地目标文件夹**即可下载，也可以一次拖回整个目录。
- 在终端切换目录后，点定位图标即可**同步文件管理器路径**。单个大文件支持暂停和校验续传。

![终端和远程文件管理器并排打开同一计算目录](./images/terminal-files.png)

以上界面使用模拟集群和示例算例。SSH 终端、队列查询和 SFTP 文件传输可独立使用。运行 VASP 需要你已有相应的计算环境和使用权限。

## 下载与反馈

在[发布页](https://github.com/maoxl123/ResearchSSH/releases/latest)选择 `.exe` 安装包。安装包未做代码签名，Windows 可能显示「未知发布者」。可将安装包的 SHA-256 与[校验文件](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe.sha256)比对。GitHub 自动生成的两个 Source code 压缩包只包含本页文档、图片和第三方声明。

ResearchSSH 可免费下载和使用，项目源码未公开。第三方组件的许可见[第三方声明](./THIRD-PARTY-NOTICES.txt)。

遇到问题可先看[中文指南](./GUIDE.md)，或在 [Issues](https://github.com/maoxl123/ResearchSSH/issues) 提供版本号和复现步骤。请隐去服务器地址、用户名、密钥和未公开的计算数据。
