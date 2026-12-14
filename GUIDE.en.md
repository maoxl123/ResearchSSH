# ResearchSSH user guide

[Download and overview](./README.en.md) · [中文指南](./GUIDE.md) · v1.7.12 · Windows 10 and 11, x64

**The Windows application and installer use Simplified Chinese.** This guide pairs English instructions with the Chinese labels you will see on screen.

This release supports SSH terminals, file transfers and Slurm or LSF queue queries. Calculation monitoring is available for **VASP only**. To get started, choose a running VASP calculation. Have your SSH login details and the directory containing `OUTCAR` or `OSZICAR` ready. A scheduler job ID is optional.

## 1. Install or upgrade

Open the [latest release](https://github.com/maoxl123/ResearchSSH/releases/latest). Under **Assets**, download the installer whose name starts with `ResearchSSH-Setup-` and ends in `-x64.exe`. Run it and choose **浏览** (Browse) to change the location. Check that the final path points to an empty local folder you can write to, then select **立即安装** (Install now).

Before upgrading, save your edits, wait for transfers to finish and check that no foreground process needs the current SSH session. Right-click the ResearchSSH icon in the Windows system tray and select **退出 ResearchSSH** (Quit ResearchSSH). Run the new installer, verify the existing installation path and version, then select **立即升级** (Upgrade now).

**Closing the window with × sends ResearchSSH to the system tray.** Connections, transfers and monitoring continue in the background. Quitting disconnects SSH and stops data collection. After restarting, reconnect to the cluster to resume monitoring active calculations.

## 2. Connect to a cluster

1. Select **新建连接** (New connection) in the sidebar. Enter a connection name, host, port and username. The default SSH port is 22. Choose a password or private key. For rotating passwords, select **动态密码（每次输入）** (Prompt each time). For multi-step login prompts, choose **交互式认证** (Keyboard-interactive authentication).
2. If you use a jump host, save a direct connection to it first. Select that connection under **SSH 跳板** (SSH jump host) on the destination server. Under **服务器分组** (Server group), select an existing group or enter a new name. Collapsing a group keeps its connections open.
3. Under **作业调度系统** (Job scheduler), select Slurm or LSF. For log monitoring alone, choose **关闭队列查询，仅监控目录日志** (Disable queue queries and monitor log files only).
4. Click **保存并连接** (Save and connect). Verify the SHA-256 host key fingerprint against a trusted reference from your cluster administrator before accepting it. Verify the jump host and destination separately. If a saved fingerprint changes, stop and check with the administrator.

A terminal opens when you connect. Use the plug icon to connect or disconnect. Select the server name to inspect queues, nodes and CPU resources. If your site permits it, enable GPU or DCU queries for the connected host under **服务器设置 → 采集设置与主机信任** (Server settings → Data collection and host trust).

## 3. Prepare files and submit a calculation

Click **文件** (Files) at the top right. Double-click a folder, or enter an absolute remote path and press Enter. In split view, select the terminal you want to use first.

| Task | How to do it |
| --- | --- |
| Match directories | The crosshair at the bottom of the file manager opens the terminal's current directory. The terminal icon inserts the file manager's path into the command line. Review it before pressing Enter. |
| Upload inputs | Drag local files or folders into the file manager. They go to the remote directory currently on display. |
| Edit an input file | Double-click a text file and press `Ctrl+S` to save it on the server. Right-click empty space to create a file or folder, or refresh the listing. |
| Move remote files | Drag the selection to a highlighted remote folder or **上级目录** (Parent directory). The pointer changes to a move cursor. Press `Esc` to cancel. |
| Download results | Drag the selection out of the application window. A blue download arrow appears beside the pointer. Drop on empty space in a local folder window to save there, or on a subfolder icon to save inside that subfolder. |

Downloads open **传输队列** (Transfer queue) at the bottom. Drag its top edge to resize it. Completed, failed, cancelled and skipped entries disappear after 60 seconds. Failed transfers with partial data remain available under **可续传** (Resumable). After a disconnect, reconnect and select **校验续传** (Verify and resume).

Submit the job in the terminal using your cluster's normal procedure. Keep the job ID returned by the scheduler. Use `Ctrl+Shift+C` and `Ctrl+Shift+V` to copy and paste. `Ctrl+C` sends an interrupt to the remote foreground process.

## 4. Monitor a VASP calculation

1. Open **任务中心 → 添加任务** (Task center → Add task). Choose the server to monitor a VASP directory directly. To link a Slurm or LSF job, select it from the queue or enter its ID and click **查询作业** (Look up job).
2. Verify **远程计算目录** (Remote calculation directory). If a script submitted from a parent directory changes into `run01` to write `OUTCAR`, select `run01`. For multiple runs, enter their parent directory, use the scan button to find VASP directories, then select the runs of interest.
3. Click **加入监控** (Start monitoring). This tracks an existing calculation without submitting another job. Click the task name for progress and plots, or the job ID for nodes, elapsed time and submission directory. Drag the divider to resize the details pane.

**监控** (Monitored) lists the directories you added, sorted by descending job ID by default. Click a parent job to expand its directories or array elements. **在算** (Running) and **排队** (Queued) include jobs from all accounts visible to you. Each list counts a parent job once. An array with both running and waiting elements can appear in both lists.

### Assess VASP progress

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
