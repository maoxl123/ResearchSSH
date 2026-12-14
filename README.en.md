<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>Software designed for computational chemists.</strong></p>
<p align="center"><a href="https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe"><b>Free download for Windows</b></a> · <a href="./GUIDE.en.md">User guide</a> · <a href="./README.md">中文</a> · <a href="./GUIDE.md">中文指南</a></p>

ResearchSSH is a Windows SSH client for research clusters. In one window, you can **find queues with available resources**, **see progress plots for individual jobs** and **drag files between your computer and the cluster**.

**v1.7.12** · Windows 10 / 11 x64 · Simplified Chinese interface and installer · Free to download and use

## Find a queue with room for your job

Compare clusters under **全部服务器** (All servers), then select one to see its Slurm partitions or LSF queues. Check which queues accept submissions, how many nodes are idle, how many cores each node has and how many CPUs and GPUs are available. Click a queue name to view its jobs.

In the example below, `short` and `debug` each have 64 CPUs available. On `short`, those CPUs are spread across two 32-core nodes. On `debug`, one 64-core node is idle. Of the two queues, only `debug` has the right node size for a job that needs 64 cores on a single node.

![Queue status, idle nodes and available CPU and GPU resources on a simulated cluster](./images/queues-resources.png)

## Follow each calculation with progress plots

The running and queued counts cover jobs visible to your account. The monitoring list shows only the calculations you add. Click a task to open its plots while keeping the other jobs in view.

This release visualizes **VASP** calculations. Compare maximum force with the convergence threshold during a relaxation, check electronic convergence and step times for a single-point calculation, or track temperature and simulated time during molecular dynamics. Once runs finish, compare their settings, curves and results and export a CSV.

![Four VASP jobs with the maximum force curve for the selected calculation](./images/vasp-monitor.png)

In this example, the maximum force for Pt(111) · CO has fallen from 0.864 to 0.042 eV/Å over 25 ionic steps. It remains above the 0.03 eV/Å target. The latest electronic step took 3.42 seconds.

## Drag files straight to their destination

- **Upload inputs.** Drag `INCAR`, `POSCAR` or an entire calculation folder from your computer into the remote file manager.
- **Download results.** Click the folder icon on a task row, select `CONTCAR` and `OUTCAR`, then drop them into the local folder of your choice. You can also download whole directories.
- **Follow the terminal.** After changing directories in the terminal, click the crosshair in the file manager to open the same path. When transferring a single large file, you can pause and verify partial data before resuming.

![Terminal and SFTP file manager open in the same remote calculation directory](./images/terminal-files.png)

These screenshots use a simulated cluster and sample calculations. SSH, queue queries and SFTP transfers work independently. Running VASP requires your own authorized access to a VASP installation.

## Download and support

Choose the `.exe` installer on the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest). Windows may show an unknown publisher because the installer is unsigned. Compare its SHA-256 hash with the [checksum file](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe.sha256). The Source code archives that GitHub generates contain only the public documentation, images and third-party notices.

ResearchSSH is free to download and use. Its source code is private. See the [third-party notices](./THIRD-PARTY-NOTICES.txt) for component licenses.

The [English guide](./GUIDE.en.md) pairs each instruction with the corresponding Chinese control. For help, [open an issue](https://github.com/maoxl123/ResearchSSH/issues) with your version and steps to reproduce the problem. Remove hostnames, usernames, credentials and unpublished research data first.
