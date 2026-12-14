# ResearchSSH user guide

[Download and overview](./README.en.md) · [中文指南](./GUIDE.md) · v1.7.12 · Windows 10 / 11 x64 · macOS 13 or later

**Both apps and the Windows installer use Simplified Chinese.** This guide pairs English instructions with the Chinese labels you will see on screen.

Once connected, select a **server name** to see which queues and resources are available, **任务中心** (Task Center) to view progress plots for individual calculations, or **文件** (Files) to upload inputs and download results. SSH, file transfers and queue queries work independently. This release parses calculation output for **VASP**.

## 1. Install or upgrade

Download the package and checksum file for your system. The commands below assume the original filename in your default Downloads folder. Compare all 64 hexadecimal characters in the output with the SHA-256 value in the matching checksum file. Letter case does not matter. **If the values differ, stop and download a fresh copy from the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest).**

| System | Package | Checksum |
| --- | --- | --- |
| Windows 10 / 11 x64 | [ResearchSSH-Setup-1.7.12-x64.exe](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-Setup-1.7.12-x64.exe.sha256) |
| macOS 13 or later · Apple silicon | [ResearchSSH-1.7.12-mac-arm64.zip](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-1.7.12-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-1.7.12-mac-arm64.zip.sha256) |
| macOS 13 or later · Intel | [ResearchSSH-1.7.12-mac-x64.zip](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-1.7.12-mac-x64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.7.12/ResearchSSH-1.7.12-mac-x64.zip.sha256) |

### macOS

1. Choose Apple menu → **About This Mac**. If **Chip** shows an Apple M-series chip, choose `arm64`. If **Processor** shows Intel, choose `x64`.
2. Open Terminal on your Mac and run only the line matching your ZIP file.

   ```sh
   shasum -a 256 ~/Downloads/ResearchSSH-1.7.12-mac-arm64.zip
   shasum -a 256 ~/Downloads/ResearchSSH-1.7.12-mac-x64.zip
   ```

3. Once the checksum matches, double-click the ZIP in Finder. Drag `ResearchSSH.app` into Applications and open it from there.

Both Mac builds use ad hoc signatures only. They lack Developer ID signatures and Apple notarization. A checksum verifies the downloaded contents but cannot establish the developer’s identity. If macOS cannot verify the developer, read [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445). Proceed only if you trust the source and keep system protections enabled. Stop if macOS reports that the app is harmful or damaged.

### Windows

Run this command in PowerShell.

```powershell
(Get-FileHash -Algorithm SHA256 "$HOME\Downloads\ResearchSSH-Setup-1.7.12-x64.exe").Hash
```

Windows may show an unknown publisher because the installer is unsigned. After verifying the source and checksum, run the installer. For a first installation, select **浏览** (Browse) to change the location. Check that the final path points to an empty local folder you can write to, then select **立即安装** (Install now).

### Closing the window and upgrading

Before upgrading, save your edits, wait for transfers to finish and check that no foreground process needs the current SSH session. Download and verify the new package before quitting.

- On **macOS**, closing the main window or pressing `⌘Q` quits the app. Minimize the window to keep your connections active. To upgrade, quit, unzip the new version and replace `ResearchSSH.app` in Applications.
- On **Windows**, closing the window with × sends ResearchSSH to the system tray. Connections, transfers and monitoring continue in the background. To upgrade, right-click the tray icon and select **退出 ResearchSSH** (Quit ResearchSSH). Run the new installer, verify the existing installation path and version, then select **立即升级** (Upgrade now).

Quitting disconnects SSH and stops data collection. After restarting, check the version in **设置** (Settings), then reconnect to the cluster to resume monitoring active calculations.

## 2. Connect to a cluster

1. Select **新建连接** (New connection) in the sidebar. Enter a connection name, host, port and username. The default SSH port is 22. Choose a password or private key. For rotating passwords, select **动态密码（每次输入）** (Prompt each time). For multi-step login prompts, choose **交互式认证** (Keyboard-interactive authentication).
2. If you use a jump host, save a direct connection to it first. Select that connection under **SSH 跳板** (SSH jump host) on the destination server. Under **服务器分组** (Server group), select an existing group or enter a new name. Collapsing a group keeps its connections open.
3. Under **作业调度系统** (Job scheduler), select Slurm or LSF. For log monitoring alone, choose **关闭队列查询，仅监控目录日志** (Disable queue queries and monitor log files only).
4. Click **保存并连接** (Save and connect). Verify the SHA-256 host key fingerprint against a trusted reference from your cluster administrator before accepting it. Verify the jump host and destination separately. If a saved fingerprint changes, stop and check with the administrator.

A terminal opens when you connect. Use the plug icon to connect or disconnect.

### Choose a queue for your job

1. Select **全部服务器** (All servers) to compare connected clusters. Click a server name to inspect its Slurm partitions or LSF queues.
2. Check the queue status. **开放提交** means the queue accepts submissions and scheduling is active. **仅排队** means it accepts jobs but is currently holding them in the queue.
3. Match your job’s requirements to idle nodes, cores per node and the available and total CPU and GPU counts. If your job needs an entire 64-core node, look for an idle node of that size. A total of 64 free CPUs spread across several nodes may not meet the requirement.

Click a queue name to see its jobs. The server overview counts shared nodes once. Check the timestamp on **缓存** (cached) figures. **未知** means a reliable figure is unavailable. Account permissions, quotas and scheduling policies still apply.

If your site permits it, enable GPU or DCU queries under **服务器设置 → 采集设置与主机信任** (Server settings → Data collection and host trust). This shows device usage on the connected SSH host. The queue table shows what the scheduler can allocate across the cluster.

![Queue status, node sizes and available resources on a simulated cluster](./images/queues-resources.png)

## 3. Prepare files and submit a calculation

Click **文件** (Files) at the top right. Double-click a folder, or enter an absolute remote path and press Enter. In split view, select the terminal you want to use first.

| Task | How to do it |
| --- | --- |
| Match directories | The crosshair at the bottom of the file manager opens the terminal's current directory. The terminal icon inserts the file manager's path into the command line. Review it before pressing Enter. |
| Upload inputs | Drag local files or folders into the file manager. They go to the remote directory currently on display. |
| Edit an input file | Double-click a text file and press `Ctrl+S` (Windows) or `⌘S` (Mac) to save it on the server. Right-click empty space to create a file or folder, or refresh the listing. |
| Move remote files | Drag the selection to a highlighted remote folder or **上级目录** (Parent directory). The pointer changes to a move cursor. Press `Esc` to cancel. |
| Download results | Select files or folders and click **下载** (Download) to choose a local folder. On Mac you can drag items in from Finder to upload. Dragging out to Finder is currently unavailable. |
| Drag to download on Windows | Drag the selection out of the application window. A blue download arrow appears beside the pointer. Drop on empty space in a local folder window to save there, or on a subfolder icon to save inside that subfolder. |

**Download a set of results.** Click the folder icon on a task row to open the calculation directory. Hold `Ctrl` (Windows) or `⌘` (Mac) while selecting files such as `CONTCAR` and `OUTCAR`, then click **下载** (Download). Downloads open **传输队列** (Transfer queue) at the bottom. Drag its top edge to resize it.

![Terminal and remote file manager open in the same simulated calculation directory](./images/terminal-files.png)

When transferring a single regular file of at least 8 MiB, you can select **暂停** (Pause) once the first writes are confirmed. Reconnect and select **校验续传** (Verify and resume) to continue. Completed, failed, cancelled and skipped entries disappear after 60 seconds. Failed transfers with partial data remain accessible under **可续传** (Resumable).

Submit the job in the terminal using your cluster's normal procedure. Keep the job ID returned by the scheduler. On both systems, `Ctrl+C` sends an interrupt to the remote foreground process.

| Terminal shortcut | Windows | Mac |
| --- | --- | --- |
| Copy / paste | `Ctrl+Shift+C` / `Ctrl+Shift+V` | `⌘C` / `⌘V` |
| Find | `Ctrl+Shift+F` | `⌘⇧F` |

## 4. Monitor a VASP calculation

1. Open **任务中心 → 添加任务** (Task center → Add task). Choose the server to monitor a VASP directory directly. To link a Slurm or LSF job, select it from the queue or enter its ID and click **查询作业** (Look up job).
2. Verify **远程计算目录** (Remote calculation directory). If a script submitted from a parent directory changes into `run01` to write `OUTCAR`, select `run01`. For multiple runs, enter their parent directory, use the scan button to find VASP directories, then select the runs of interest.
3. Click **加入监控** (Start monitoring). This tracks an existing calculation without submitting another job. Click the task name for progress and plots, or the job ID for nodes, elapsed time and submission directory. Drag the divider to resize the details pane.

**监控** (Monitored) lists the directories you added, sorted by descending job ID by default. Click a parent job to expand its directories or array elements. **在算** (Running) and **排队** (Queued) include jobs from all accounts visible to you. Each list counts a parent job once. An array with both running and waiting elements can appear in both lists.

### Assess VASP progress

Click a task name to open **进展** (Progress). Switch between **最大力** (Maximum force), **能量** (Energy) and **电子收敛** (Electronic convergence). In the simulated Pt(111) · CO calculation below, the maximum force has fallen from 0.864 to 0.042 eV/Å over 25 ionic steps. It is still above the 0.03 eV/Å target. The plot shows the downward trend despite occasional increases.

![Monitored jobs and the maximum force for the selected relaxation](./images/vasp-monitor.png)

| Calculation | What to check first |
| --- | --- |
| Geometry optimization | For negative `EDIFFG`, check whether the maximum force falls below the magnitude of the threshold. For positive `EDIFFG`, follow the free-energy change between successive ionic steps. Confirm convergence from the VASP termination message. |
| Static single point | Check electronic convergence against `EDIFF`. Reported forces provide context but cannot establish electronic convergence. |
| Molecular dynamics | Track temperature, completed steps and simulated time. Compare the temperature trend with the target where applicable. |

To verify forces, look for `FORCES: max atom, RMS` in `OUTCAR`. The first value is the maximum force in eV/Å.

**最近电子步用时** (Latest electronic step time) reports the wall time from the latest completed `LOOP:` entry in `OUTCAR`. The adjacent average covers up to five recent electronic steps. If a step takes unusually long, hover over the reading to identify the step and inspect the corresponding output.

## 5. Review results and remove records

Finished runs stay in **监控** (Monitored). Filter by **完成** (Completed) to find successful runs. Check convergence separately, even when the scheduler reports a normal exit. In **结果对比** (Compare results), select comparable VASP runs to compare parameters, results and curves or export a CSV.

If you resubmit in the same directory, open **更多任务操作 → 编辑任务** (More task actions → Edit task) to link the new job. **Opening a terminal, browsing files or downloading from a historical run accesses the current remote directory.** Verify which run produced the files before using them.

| Action | What it removes |
| --- | --- |
| Trash icon on a monitored task | Permanently removes local records and curves for all runs of that task. Remote jobs keep running and remote files remain intact. |
| Trash icon in the transfer queue | Removes an ordinary queue entry locally. For a resumable transfer, confirming **放弃断点** (Discard partial transfer) also removes its temporary file. |
| Right-click → **删除** (Delete) in the file manager | Permanently deletes the selected remote files or empty folders after confirmation. |

## 6. Settings and troubleshooting

Open **设置** (Settings) at the bottom right to check the version, adjust the theme and terminal font, or toggle completion notifications. **导出配置** (Export configuration) saves connection and task settings without credentials. After importing, supply credentials and verify the host fingerprints again.

| Problem | First checks |
| --- | --- |
| The crosshair cannot locate the current directory | Check that the terminal and file manager use the same server. Run `pwd` in the terminal, wait for the full path, then click the crosshair again. |
| A job is missing | Clear the search and job name prefix. Check the server and status filters. For query errors, open **全部作业 → 诊断** (All jobs → Diagnostics) and verify the scheduler and command directory. |
| **等待日志** (Waiting for logs) or unchanged readings | Check the actual output path, read permissions and last write time. After reconnecting, select **立即采集** (Collect now) to read the latest output. |
| Keystrokes echo slowly | If a large transfer on the same connection has a pause button, pause it and check whether responsiveness improves. Then check the network and remote host load. |
