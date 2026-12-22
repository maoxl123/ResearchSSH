<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>SSH software designed for computational chemists.</strong></p>
<p align="center"><a href="./GUIDE.en.md">User guide</a> · <a href="./README.md">中文</a> · <a href="./GUIDE.md">中文指南</a></p>

ResearchSSH is an SSH client for research clusters. In one window, you can **find queues with available resources**, **see progress plots for individual calculations** and **quickly upload inputs and download results**.

**v1.9.1** · Simplified Chinese interface · Free to download and use

| System | Download | Checksum |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows installer](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.1/ResearchSSH-Setup-1.9.1-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.1/ResearchSSH-Setup-1.9.1-x64.exe.sha256) |
| macOS 13 or later · Apple silicon | [Mac arm64](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.1/ResearchSSH-1.9.1-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.9.1/ResearchSSH-1.9.1-mac-arm64.zip.sha256) |

**Upgrading?** Use **设置 → 检查更新** (Settings → Check for updates). On v1.7.12, download the package manually from the table above. Save your work, wait for transfers to finish and quit the old version. On Windows, quit from the system tray.

The Mac download requires Apple silicon. Choose Apple menu → **About This Mac** to check your chip. The Mac app uses an ad hoc signature and has no Developer ID signature or Apple notarization. See the [installation and verification instructions](./GUIDE.en.md#1-install-or-upgrade) before opening the app.

## v1.9.1 · What’s new

- **Credits for each feature (Contributor: maoxl123)** Each feature in What’s New now lists its contributors. Click the version number in Settings to read the notes again.

### Features in the 1.9 series

- **Switch terminals (Contributor: maoxl123)** Use `Ctrl+Tab` and `Ctrl+Shift+Tab` to cycle forward and back in tab order. On Mac, use Control for both.
- **Connect a group (Contributor: Alreschia)** Open a group of terminals in one click. The file manager remembers the last directory for each server.
- **Choose a network adapter (Contributor: maoxl123)** Assign a local or connected VPN adapter to a group and override it per server.
- **Import and authenticate (Contributor: Alreschia)** Import servers from `.ssh/config`, manage shared keys and configure proxies.
- **Move your settings (Contributors: Alreschia, maoxl123)** Move connections, group network settings, monitored tasks and preferences with `Research.json`.

See [connection and network settings](./GUIDE.en.md#2-connect-to-a-cluster) and [terminal shortcuts](./GUIDE.en.md#work-with-terminals).

## Find a queue with room for your job

Compare clusters under **全部服务器** (All servers), then select one to see its Slurm partitions or LSF queues. Check which queues accept submissions, how many nodes are idle, how many cores each node has and how many CPUs and GPUs are available. Click a queue name to view its jobs.

In the example below, `short` and `debug` each have 64 CPUs available. On `short`, those CPUs are spread across two 32-core nodes. On `debug`, one 64-core node is idle. Of the two queues, only `debug` has the right node size for a job that needs 64 cores on a single node.

![Queue status, idle nodes and available CPU and GPU resources on a simulated cluster](./images/queues-resources.png)

## Follow each calculation with progress plots

The running and queued counts cover jobs visible to your account. The monitoring list shows only the calculations you add. Click a task to open its plots while keeping the other jobs in view.

| Calculation | What to watch |
| --- | --- |
| VASP | Compare maximum force with the convergence threshold during relaxation. Check electronic convergence and time per electronic step for single points. Follow temperature and simulated time during molecular dynamics. |
| KMC, eKMC and rKMC | Track steps, simulated time and step rate. Depending on the log fields, follow surface changes, Pt jumps or CO₂ reaction events. |
| GPUMD and NEP | Check temperature, energy and pressure during dynamics, or compare training and test errors when fitting a potential. |
| MC / Basin Hopping and batch optimization | Inspect search steps, energies and acceptance rates, or count converged, unconverged and failed structures across a batch. |

Expand a job to see its directories or array elements. Compare settings, curves and results across runs and export a CSV. Groups that track submissions in Notion can also [sync running jobs in read-only mode](./GUIDE.en.md#optional-read-only-notion-sync).

![Four VASP jobs with the maximum force curve for the selected calculation](./images/vasp-monitor.png)

In this example, the maximum force for Pt(111) · CO has fallen from 0.864 to 0.042 eV/Å over 25 ionic steps. It remains above the 0.03 eV/Å target. The latest electronic step took 3.42 seconds.

## Work in the terminal and transfer files

Double-click a server name to open a terminal. Right-click a tab to split the view horizontally or vertically. Review and edit multiple lines before pasting them together or sending them one by one. The bottom bar shows average latency for the active SSH connection.

- **Upload inputs.** Drag `INCAR`, `POSCAR` or an entire calculation folder from your computer into the remote file manager.
- **Download results.** Click the folder icon on a task row, select `CONTCAR` and `OUTCAR` or an entire directory, then click **下载** (Download) to choose where to save them. On Windows you can also drag the selection into a folder in File Explorer.
- **Follow the terminal.** After changing directories in the terminal, click the crosshair in the file manager to open the same path. When transferring a single large file, you can pause and verify partial data before resuming.
- **Inspect results.** File modification times include seconds. Double-click a supported image, PDF or Office document to open a temporary copy in your default app. Edits stay local.

![Terminal and SFTP file manager open in the same remote calculation directory](./images/terminal-files.png)

These screenshots use a simulated cluster and sample calculations. SSH, queue queries and SFTP transfers work independently. You or your institution must provide the calculation software and any required licenses.

## Download and support

Choose the package for your system and its matching `.sha256` file on the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest). Windows may show an unknown publisher because the installer is unsigned. On macOS, unzip the archive and drag `ResearchSSH.app` into Applications. If macOS blocks the app, follow [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445) and keep system protections enabled. The Source code archives that GitHub generates contain only the public documentation, images and third-party notices.

ResearchSSH is free to download and use. Its source code is private. See the [third-party notices](./THIRD-PARTY-NOTICES.txt) for component licenses.

The [English guide](./GUIDE.en.md) pairs each instruction with the corresponding Chinese control. For help, [open an issue](https://github.com/maoxl123/ResearchSSH/issues) with your version and steps to reproduce the problem. Remove hostnames, usernames, credentials and unpublished research data first.
