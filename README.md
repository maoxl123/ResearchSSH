<p align="center"><img src="./images/researchssh.png" width="48" alt=""></p>
<h1 align="center">ResearchSSH</h1>
<p align="center"><strong>SSH software designed for computational chemists.</strong></p>
<p align="center"><a href="./GUIDE.en.md">User guide</a> · <a href="./README.zh-CN.md">中文</a> · <a href="./GUIDE.md">中文指南</a></p>

ResearchSSH is an SSH client for research clusters. In one window, you can **find queues with available resources**, **see progress plots for individual calculations** and **quickly upload inputs and download results**.

**v1.12.0** · English and Simplified Chinese · Free to download and use

| System | Download | Checksum |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows installer](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-Setup-1.12.0-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-Setup-1.12.0-x64.exe.sha256) |
| macOS 13 or later · Apple silicon | [Mac arm64](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-1.12.0-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.12.0/ResearchSSH-1.12.0-mac-arm64.zip.sha256) |

**Upgrading?** Use **Settings → Updates → Check for Updates** (设置 → 软件更新 → 检查更新). On v1.7.12, download the package manually from the table above. Save your work, wait for transfers to finish and quit the old version. On Windows, quit from the system tray.

The Mac download requires Apple silicon. Choose Apple menu → **About This Mac** to check your chip. The Mac app uses an ad hoc signature and has no Developer ID signature or Apple notarization. The Mac package has passed static checks but has not been tested on Mac hardware. See the [installation and verification instructions](./GUIDE.en.md#1-install-or-upgrade) before opening the app.

## v1.12.0 · What’s new

- **Switch languages without reconnecting (Contributor: maoxl123)** Choose English, Simplified Chinese or System default in **Settings → Appearance → Language**. Your sessions and unsaved edits stay open. The Windows installer has a separate language selector.
- **Manage jobs in batches (Contributor: maoxl123)** Select multiple jobs or a whole group to start monitoring. Remove several entries from the list without cancelling the jobs on the cluster.
- **Select files by dragging (Contributor: maoxl123)** Drag a selection box across files and folders to work with them together.
- **Select jobs with a different Notion server name (Contributor: maoxl123)** Checkboxes are available when the job ID, submission minute and working directory uniquely identify a match.

[Release notes and downloads](https://github.com/maoxl123/ResearchSSH/releases/tag/v1.12.0)

<details>
<summary>Previous release and contributors · v1.11.0</summary>

- **Keep unsaved edits (Contributor: maoxl123)** When you quit, save remote edits to the server or keep a local copy. If the remote file changed, your draft stays open for review.
- **See jobs and plots together (Contributor: maoxl123)** Keep the job ID, status and progress plot in view in a narrow window or beside the file manager. Check maximum force and electronic step time in the VASP task list.
- **Inspect the last five steps (Contributor: maoxl123)** Switch between the full VASP plot and its last five steps. Use the arrow keys to compare each value with the threshold and press `Enter` to open the data table.
- **Keyboard and accessibility (Contributor: maoxl123)** Enlarge interface text up to 200% independently of the terminal font. Review a snapshot of terminal output, adjust screen reader settings and find shortcuts in the app or the Mac menu.
- **Compare node hardware (Contributor: maoxl123)** Expand a queue to see CPU models, sockets, cores per socket and available GPUs or Hygon DCUs where reported. You can add missing model names locally.

[See all changes since v1.9.1](https://github.com/maoxl123/ResearchSSH/releases/tag/v1.11.0)

</details>

<details>
<summary>Earlier features and contributors · v1.9</summary>

- **Switch terminals (Contributor: maoxl123)** Use `Ctrl+Tab` and `Ctrl+Shift+Tab` to cycle forward and back in tab order. On Mac, use Control for both.
- **Connect a group (Contributor: Alreschia)** Open a group of terminals in one click. The file manager remembers the last directory for each server.
- **Choose a network adapter (Contributor: maoxl123)** Assign a local or connected VPN adapter to a group and override it per server.
- **Import and authenticate (Contributor: Alreschia)** Import servers from `.ssh/config`, manage shared keys and configure proxies.
- **Move your settings (Contributors: Alreschia, maoxl123)** Move connections, group network settings, monitored tasks and preferences with `Research.json`.

See [connection and network settings](./GUIDE.en.md#2-connect-to-a-cluster) and [terminal shortcuts](./GUIDE.en.md#work-with-terminals).

</details>

## Find a queue with room for your job

Compare clusters under **All Servers**, then click a server to see its Slurm partitions or LSF queues. Check idle nodes and available CPUs, GPUs or DCUs. Expand **Node configuration** to compare sockets, cores per socket and accelerator models where available. Click a queue name to see its jobs.

In the example below, `short` and `debug` each have 64 CPUs available. On `short`, those CPUs are spread across two 32-core nodes. On `debug`, one 64-core node is idle. Of the two queues, only `debug` has the right node size for a job that needs 64 cores on a single node.

![Queue status, idle nodes and available CPU and GPU resources on a simulated cluster](./images/queues-resources-en.png)

## Follow each calculation with progress plots

The running and queued counts cover jobs visible to your account. The monitoring list shows only the calculations you add. Click a task to open its plots while keeping the other jobs in view.

| Calculation | What to watch |
| --- | --- |
| VASP | Compare maximum force with the convergence threshold during relaxation. Check electronic convergence and time per electronic step for single points. Follow temperature and simulated time during molecular dynamics. |
| KMC, eKMC and rKMC | Track steps, simulated time and step rate. Depending on the log fields, follow surface changes, Pt jumps or CO₂ reaction events. |
| GPUMD and NEP | Check temperature, energy and pressure during dynamics, or compare training and test errors when fitting a potential. |
| MC / Basin Hopping and batch optimization | Inspect search steps, energies and acceptance rates, or count converged, unconverged and failed structures across a batch. |

Expand a job to see its directories or array elements. Compare settings, curves and results across runs and export a CSV. Groups that track submissions in Notion can also [sync running jobs in read-only mode](./GUIDE.en.md#optional-read-only-notion-sync).

![Four VASP jobs with the maximum force curve for the selected calculation](./images/vasp-monitor-en.png)

In the example, the latest electronic step took 3.42 seconds. At ionic step 25 the maximum force is 0.042 eV/Å, still **40% above** the 0.03 eV/Å target. [Inspect the last five steps](./GUIDE.en.md#assess-vasp-progress) to see whether the force is still falling.

## Work in the terminal and transfer files

Double-click a server name to open a terminal. Right-click a tab to split the view horizontally or vertically. Review and edit multiple lines before pasting them together or sending them one by one. The bottom bar shows average latency for the active SSH connection.

- **Upload inputs.** Drag `INCAR`, `POSCAR` or an entire calculation folder from your computer into the remote file manager.
- **Download results.** Click the folder icon on a task row, select `CONTCAR` and `OUTCAR` or an entire directory, then click **Download** to choose where to save them. On Windows you can also drag the selection into a folder in File Explorer.
- **Follow the terminal.** After changing directories in the terminal, click the crosshair in the file manager to open the same path. When transferring a single large file, you can pause and verify partial data before resuming.
- **Inspect results.** File modification times include seconds. Double-click a supported image, PDF or Office document to open a temporary copy in your default app. Edits stay local.

![File actions next to the monitored VASP calculation in the English interface](./images/terminal-files-en.png)

These screenshots use a simulated cluster and sample calculations. SSH, queue queries and SFTP transfers work independently. You or your institution must provide the calculation software and any required licenses.

## Download and support

Choose the package for your system and its matching `.sha256` file on the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest). Windows may show an unknown publisher because the installer is unsigned. On macOS, unzip the archive and drag `ResearchSSH.app` into Applications. If macOS blocks the app, follow [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445) and keep system protections enabled. The Source code archives that GitHub generates contain only the public documentation, images and third-party notices.

ResearchSSH is free to download and use. Its source code is private. See the [third-party notices](./THIRD-PARTY-NOTICES.txt) for component licenses.

The [English guide](./GUIDE.en.md) covers setup, job monitoring, file transfers and keyboard shortcuts. For help, [open an issue](https://github.com/maoxl123/ResearchSSH/issues) with your version and steps to reproduce the problem. Remove hostnames, usernames, credentials and unpublished research data first.
