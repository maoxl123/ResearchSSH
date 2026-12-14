<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>为计算化学家设计的软件</strong><br>Software designed for computational chemists.</p>
<p align="center"><a href="https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe"><b>免费下载 Windows 版</b></a> · <a href="./GUIDE.md">中文使用指南</a> · <a href="./README.en.md">English</a> · <a href="./GUIDE.en.md">User guide</a></p>

ResearchSSH 把 SSH 终端、远程文件和作业队列放在同一个窗口。连接集群后，选中运行中的 VASP 计算，就能看到最大力离收敛阈值还有多远、一个电子步需要多久，以及最近几步的变化。

**v1.7.12** · Windows 10 / 11 x64 · 简体中文界面 · 计算监控仅支持 VASP

![VASP 任务中心，包含四个结构优化作业与最大力变化曲线](./images/vasp-monitor.png)

图中是模拟数据。第一个作业已完成 25 个离子步，最大力为 0.042 eV/Å，仍高于 0.03 eV/Å 的阈值。最近一个电子步耗时 3.42 秒，近五步平均 3.48 秒。

## 从第一个算例开始

1. [下载安装包](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe)，安装后点左侧「新建连接」。填写集群地址和账号，首次连接时向管理员核对主机指纹。
2. 打开「任务中心 → 添加任务」，选择服务器，填写实际写入 `OUTCAR` 或 `OSZICAR` 的目录。已有作业号时可以关联 Slurm 或 LSF 作业。
3. 点「加入监控」，再点任务名称查看进展。若有多个算例，可以扫描共同的父目录，勾选要看的计算。

监控只读取已有计算的输出。提交作业仍在终端中完成。运行 VASP 需要你自己有权使用的计算环境。

## 日常使用

| 想了解的问题 | 在哪里看 |
| --- | --- |
| 结构优化还要继续吗？ | 查看最大力曲线、收敛阈值和能量变化，并核对 VASP 的终止信息。 |
| 单点计算为什么慢？ | 对照电子收敛、电子步数和最近几步的耗时。 |
| 分子动力学跑到哪里了？ | 查看温度趋势、模拟时间和已完成步数。 |
| 作业还在排队吗？ | 「在算」和「排队」覆盖当前账号可见的队列，「监控」只显示自己添加的计算。 |
| 怎么核对原始结果？ | 从任务行打开终端或文件管理器，查看日志、下载结果，或在「结果对比」中对照计算轮次并导出 CSV。 |

![深色终端和文件管理器，示例显示 Slurm 队列与 VASP 输出](./images/terminal-files.png)

## 下载与反馈

在[发布页](https://github.com/maoxl123/ResearchSSH/releases/latest)选择 `.exe` 安装包。安装包未做代码签名，Windows 可能显示「未知发布者」。可将安装包的 SHA-256 与[校验文件](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe.sha256)比对。GitHub 自动生成的两个 Source code 压缩包只包含本页文档、图片和第三方声明。

ResearchSSH 可免费下载和使用，项目源码未公开。第三方组件的许可见[第三方声明](./THIRD-PARTY-NOTICES.txt)。

遇到问题可先看[中文指南](./GUIDE.md)，或在 [Issues](https://github.com/maoxl123/ResearchSSH/issues) 提供版本号和复现步骤。请隐去服务器地址、用户名、密钥和未公开的计算数据。
