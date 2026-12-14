<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>Software designed for computational chemists.</strong></p>
<p align="center"><a href="https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe"><b>Free download for Windows</b></a> · <a href="./GUIDE.en.md">User guide</a> · <a href="./README.md">中文</a> · <a href="./GUIDE.md">中文指南</a></p>

ResearchSSH brings SSH terminals, remote files and a cluster job queue into one window. Select a running VASP calculation to see how close the maximum force is to the convergence threshold and how long each electronic step takes.

**v1.7.12** · Windows 10 / 11 x64 · Simplified Chinese interface and installer · VASP-only calculation monitoring

![Four simulated VASP jobs with the maximum force plotted against ionic step](./images/vasp-monitor.png)

In this example, the first relaxation has completed 25 ionic steps. The maximum force is 0.042 eV/Å, still above the 0.03 eV/Å threshold. The latest electronic step took 3.42 seconds, close to the five-step average of 3.48 seconds.

## Follow your first calculation

1. [Download the installer](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe). Open ResearchSSH and select **新建连接** (New connection). Enter your cluster details and verify the host fingerprint with your administrator.
2. Open **任务中心 → 添加任务** (Task Center → Add task). Select the server and the directory where VASP writes `OUTCAR` or `OSZICAR`. You can also link a Slurm or LSF job ID.
3. Select **加入监控** (Start monitoring), then click the task name to inspect the run. For multiple calculations, scan a parent directory and select the runs you want to follow.

Submit jobs in the terminal as usual. Monitoring reads existing output. You need your own authorized access to a VASP installation.

## What to check

| Question | Where to look |
| --- | --- |
| Is a relaxation approaching convergence? | Inspect the maximum force, threshold and energy changes. Confirm the outcome in the VASP output. |
| Why is a single-point calculation taking longer? | Check electronic convergence, the step count and recent step times. |
| How far has a molecular dynamics run progressed? | Follow temperature, simulated time and completed steps. |
| Is a job still queued? | Running and queued counts include jobs visible to your account. Your monitoring list contains only runs you added. |
| How do I check the underlying files? | Open the terminal or file manager from a task row. Inspect logs, download results or compare runs and export a CSV. |

![Dark terminal and SFTP file manager with simulated Slurm and VASP output](./images/terminal-files.png)

## Download and support

Choose the `.exe` installer on the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest). Windows may show an unknown publisher because the installer is unsigned. Compare its SHA-256 hash with the [checksum file](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe.sha256). The Source code archives that GitHub generates contain only the public documentation, images and third-party notices.

ResearchSSH is free to download and use. Its source code is private. See the [third-party notices](./THIRD-PARTY-NOTICES.txt) for component licenses.

The [English guide](./GUIDE.en.md) pairs each instruction with the corresponding Chinese control. For help, [open an issue](https://github.com/maoxl123/ResearchSSH/issues) with your version and steps to reproduce the problem. Remove hostnames, usernames, credentials and unpublished research data first.
