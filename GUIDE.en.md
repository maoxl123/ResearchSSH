# ResearchSSH user guide

[Download and overview](./README.en.md) · [中文指南](./GUIDE.md) · v1.11.0 · Windows 10 / 11 x64 · macOS 13 or later on Apple silicon

**The app and the Windows installer use Simplified Chinese.** This guide pairs English instructions with the Chinese labels you will see on screen.

Click a **server name** to check queue availability and resources, open **文件** (Files) to transfer inputs and results, or use **任务中心** (Task Center) to plot calculation progress. You can monitor VASP, KMC (including eKMC and rKMC), GPUMD, NEP, MC / Basin Hopping and batch optimization runs.

## 1. Install or upgrade

**Upgrading from v1.7.12?** Download v1.11.0 manually using the links below. Verify the package, then follow [Closing the window and upgrading](#closing-the-window-and-upgrading). The new version can check for future updates.

Download the package and checksum file for your system. The commands below assume the original filename in your default Downloads folder. Compare all 64 hexadecimal characters in the output with the SHA-256 value in the matching checksum file. Letter case does not matter. **If the values differ, stop and download a fresh copy from the [release page](https://github.com/maoxl123/ResearchSSH/releases/latest).**

| System | Package | Checksum |
| --- | --- | --- |
| Windows 10 / 11 x64 | [ResearchSSH-Setup-1.11.0-x64.exe](https://github.com/maoxl123/ResearchSSH/releases/download/v1.11.0/ResearchSSH-Setup-1.11.0-x64.exe) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.11.0/ResearchSSH-Setup-1.11.0-x64.exe.sha256) |
| macOS 13 or later · Apple silicon | [ResearchSSH-1.11.0-mac-arm64.zip](https://github.com/maoxl123/ResearchSSH/releases/download/v1.11.0/ResearchSSH-1.11.0-mac-arm64.zip) | [SHA-256](https://github.com/maoxl123/ResearchSSH/releases/download/v1.11.0/ResearchSSH-1.11.0-mac-arm64.zip.sha256) |

### macOS

1. Choose Apple menu → **About This Mac** and confirm that the Mac uses Apple silicon. Download the `arm64` ZIP.
2. Open Terminal and run this command to verify the ZIP file.

   ```sh
   shasum -a 256 ~/Downloads/ResearchSSH-1.11.0-mac-arm64.zip
   ```

3. Once the checksum matches, double-click the ZIP in Finder. Drag `ResearchSSH.app` into Applications and open it from there.

The Mac app uses an ad hoc signature and has no Developer ID signature or Apple notarization. A checksum verifies the downloaded contents but cannot establish the developer’s identity. If macOS cannot verify the developer, read [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445). Proceed only if you trust the source and keep system protections enabled. Stop if macOS reports that the app is harmful or damaged.

### Windows

Run this command in PowerShell.

```powershell
(Get-FileHash -Algorithm SHA256 "$HOME\Downloads\ResearchSSH-Setup-1.11.0-x64.exe").Hash
```

Windows may show an unknown publisher because the installer is unsigned. After verifying the source and checksum, run the installer. For a first installation, select **浏览** (Browse) to change the location. Check that the final path points to an empty local folder you can write to, then select **立即安装** (Install now).

### Closing the window and upgrading

Before upgrading, save your edits, wait for transfers to finish and check that no foreground process needs the current SSH session. Download and verify the new package before quitting.

- On **macOS**, closing the main window or pressing `⌘Q` quits the app. Minimize the window to keep your connections active. To upgrade, quit, unzip the new version and replace `ResearchSSH.app` in Applications.
- On **Windows**, closing the window with × sends ResearchSSH to the system tray. Connections, transfers and monitoring continue in the background. To upgrade, right-click the tray icon and select **退出 ResearchSSH** (Quit ResearchSSH). Run the new installer, verify the existing installation path and version, then select **立即升级** (Upgrade now).

Quitting disconnects SSH and stops data collection. After restarting, check the version in **设置** (Settings), then reconnect to the cluster to resume monitoring active calculations.

### Check for updates

Open **设置 → 软件更新 → 检查更新** (Settings → Software updates → Check for updates). By default, ResearchSSH checks GitHub for new releases daily. You can turn off **自动检查更新** (Automatic update checks) and still check manually. No GitHub sign-in is required. Update checks do not send SSH settings, credentials, terminal contents or calculation data.

When a notification appears, choose **查看更新** (View update) or **稍后提醒** (Remind me later). In Settings, **更新说明** (Release notes) opens the release page and **下载更新** (Download update) opens the download for your platform in your browser. Checking and downloading keep your sessions open. Verify the new package and quit the app before installing it.

The first time you open the home screen after upgrading, **本次更新** (What's new) lists the changes for this version and the contributors to each feature. Click the version number in Settings to read them again, even offline.

## 2. Connect to a cluster

1. Select **新建连接** (New connection) in the sidebar. Enter a connection name, host, port and username. The default SSH port is 22. Use automatic authentication or choose a password or private key. For rotating passwords, select **动态密码（每次输入）** (Prompt each time). For multi-step login prompts, choose **交互式认证** (Keyboard-interactive authentication).
2. If you use a jump host, save a direct connection to it first. Select that connection under **网络与主机信任 → SSH 跳板** (Network and host trust → SSH jump host) on the destination server. Under **服务器分组** (Server group), select an existing group or enter a new name. Collapsing a group keeps its connections open.
3. Under **调度与监控 → 作业调度系统** (Scheduling and monitoring → Job scheduler), select Slurm or LSF. For log monitoring alone, choose **关闭队列查询，仅监控目录日志** (Disable queue queries and monitor log files only).
4. Click **保存并连接** (Save and connect). Verify the SHA-256 host key fingerprint against a trusted reference from your cluster administrator before accepting it. Verify the jump host and destination separately. If a saved fingerprint changes, stop and check with the administrator.

You can paste an SSH command such as `ssh user@cluster@host.example -p 22` into **连接名称** (Connection name) or **主机地址** (Host address). ResearchSSH uses the last `@` to separate the username from the host and fills in the port. Check the values before saving. Pasting here never runs the command.

**连接** (Connect) and **保存并连接** (Save and connect) leave you on the current page. Click a server name once to see its resources. **Double-click the name to open a terminal.** If the server is offline, ResearchSSH connects first. Use **新建终端** (New terminal) for another tab. The plug icon connects or disconnects the server.

### Import servers and manage keys

1. In **添加服务器** (Add server), choose **导入 .ssh/config** and open your UTF-8 OpenSSH configuration file. Preview the results and select groups or individual servers, up to 200 at a time. Existing names are unchecked by default. Importing adds connections and preserves your existing entries.
2. Check the first matching `IdentityFile` path for each host. The importer supports wildcard rules, group comments and a single `ProxyJump` hop. Move the relevant Host entries into one file if you use `Include` or `Match`. The preview flags and skips connections with unsupported proxies or jump hosts.
3. Under **设置 → 连接与认证 → 私钥文件** (Settings → Connections and authentication → Private keys), choose a shared key or approve the use of default keys. Automatic authentication tries the server key, shared key and approved default keys in that order. If key authentication fails and the server allows passwords, it tries the saved password, then prompts as needed. Complete any additional verification required by the server.
4. Choose **批量修改认证方式** (Change authentication in bulk) to apply a method to selected servers or groups. Switching between password and automatic login keeps the saved login password. Other changes can remove incompatible credentials.

![Preview of a simulated OpenSSH configuration with groups and individual hosts](./images/group-import.png)

### Use a local network and a VPN together

Sign in to your organization's VPN first. Right-click a group or click its network icon. Assign Ethernet or Wi-Fi to the local group and the VPN adapter to the remote group. For an individual server, **网络出口** (Network interface) lets you follow the group, pick an adapter or use system routing. Changes take effect on the next connection. Existing sessions stay open.

A selected adapter needs a distinct, usable IPv4 address. ResearchSSH stops the connection if the adapter is unavailable or the address is ambiguous. It leaves system routes and VPN sign-in to your computer and VPN client. Follow your organization's network policies.

Under **网络与主机信任 → 网络代理** (Network and host trust → Proxy), configure an unauthenticated SOCKS5, HTTPS or HTTP CONNECT proxy per server. If you select an adapter, ResearchSSH uses it to reach the proxy. For a jump connection, set the adapter and proxy on the jump host.

### Connect a group and switch tabs

Click **连接组** (Connect group) to open terminals and the file manager. ResearchSSH reuses active terminals and continues to the next server if one fails. **停止** (Stop) leaves the sessions already opened intact. Use `Ctrl+Tab` to move forward or `Ctrl+Shift+Tab` to move back. Both wrap around. Switching between servers in the group restores each server's directory.

### Choose a queue for your job

1. Select **全部服务器** (All servers) to compare connected clusters. Click a server name to inspect its Slurm partitions or LSF queues.
2. Check the queue status. **开放提交** means the queue accepts submissions and scheduling is active. **仅排队** means it accepts jobs but is currently holding them in the queue.
3. Match your job’s requirements to idle nodes, cores per node and the available and total CPU, GPU or DCU counts. If your job needs an entire 64-core node, look for an idle node of that size. A total of 64 free CPUs spread across several nodes may not meet the requirement.

Click a queue name to see its jobs. The server overview counts shared nodes once. Check the timestamp on **缓存** (cached) figures. **未知** means a reliable figure is unavailable. Account permissions, quotas and scheduling policies still apply.

Expand **节点配置** (Node configuration) to see the CPU model, sockets, cores per socket, threads per core, memory and accelerators. Click a queue’s configuration to count nodes by hardware type. The scheduler’s CPU count may differ from the physical core count. Use **补充型号** (Add model) to label missing models locally.

Slurm queues list GPUs and Hygon DCUs separately. If your site permits it, enable GPU or DCU queries under **服务器设置 → 调度与监控 → 当前主机设备监控** (Server settings → Scheduling and monitoring → Monitor devices on this host). This shows device usage on the SSH host. The queue table shows the resources the scheduler can allocate.

![Queue status, node sizes and available resources on a simulated cluster](./images/queues-resources.png)

## 3. Prepare files and submit a calculation

Click **文件** (Files) at the top right to open **文件管理器** (File manager). Double-click a folder, or enter an absolute remote path and press Enter. Click **修改时间** (Modified) to sort by the date and time of the last change, shown to the second in your local time zone.

When you right-click a selected file, **当前项** (Current item) acts on that file alone. Actions under **已选** (Selection) apply to all selected items. Use `Shift+F10` to open the menu from the keyboard.

| Task | How to do it |
| --- | --- |
| Match directories | Select a terminal on the same server. Click the crosshair at the bottom of the file manager to open that terminal’s working directory. Click the terminal icon to insert the displayed path at the prompt. Review it before pressing Enter. |
| Upload inputs | Drag local files or folders into the file manager. They go to the remote directory currently on display. |
| Edit an input file | Double-click a UTF-8 text file up to 32 MiB. Press `Ctrl+S` (Windows) or `⌘S` (Mac) to save to the server. Right-click empty space to create a file or folder, or refresh the listing. |
| Open an image or document | Double-click a supported image, PDF or Office file to open a temporary copy in your computer’s default app. You can also right-click and choose **用本机应用打开副本** (Open a local copy). Edits stay local. Save a copy and upload it to update the server. If there is no viewer, use **下载文件** (Download file). |
| Copy a name or path | Right-click the item and choose **复制名称** (Copy name) or **复制路径** (Copy path). |
| Move remote files | Drag the selection to a highlighted remote folder or **上级目录** (Parent directory). Press `Esc` to cancel. For a different destination on the same server, right-click the selection and choose **移动到…** (Move to). |
| Download results | Select files or folders and click **下载** (Download) to choose a local folder. On Mac you can drag items in from Finder to upload. Dragging out to Finder is currently unavailable. |
| Drag to download on Windows | Drag files out of the app. Drop them on the desktop, on empty space in a File Explorer window or on a folder icon to download there. If ResearchSSH cannot identify the destination, it asks you to choose a folder. |

**Protect unsaved edits**　When you quit with unsaved changes, you can save to the server, save a local copy, discard the edits or cancel quitting. Save a local copy if disconnected. A failed save or a conflicting remote change leaves your draft open for review. Save manually after reconnecting. A forced quit or power failure can still lose unsaved work.

**Download a set of results.** Click the folder icon on a task row to open the calculation directory. Hold `Ctrl` (Windows) or `⌘` (Mac) while selecting files such as `CONTCAR` and `OUTCAR`, then click **下载** (Download). Downloads open **传输队列** (Transfer queue) at the bottom. Drag its top edge to resize it.

![Terminal and remote file manager open in the same simulated calculation directory](./images/terminal-files.png)

**Open the current directory in WinSCP on Windows.** Click **WinSCP** at the bottom right of the file manager. Choose the installed WinSCP.exe if prompted. WinSCP establishes a separate SFTP session. Verify the host and sign in again. ResearchSSH does not send passwords, private key contents or passphrases to WinSCP. Keep ResearchSSH open when using a specific adapter or an HTTPS proxy.

For a single regular file of at least 8 MiB, select **暂停** (Pause) after the first writes are confirmed. Reconnect and choose **校验续传** (Verify and resume). Completed, failed, cancelled and skipped entries leave the main list after 60 seconds. **最近失败** (Recent failures) shows up to 20 failures from the past 24 hours. Find partial transfers under **可续传** (Resumable).

### Work with terminals

Right-click inside the terminal to copy, paste, find text or jump between commands. Jumping selects a command line in the terminal buffer without running it again. **`Ctrl+C` sends an interrupt** to the foreground process on both systems.

| Terminal shortcut | Windows | Mac |
| --- | --- | --- |
| Copy / paste | `Ctrl+Shift+C` / `Ctrl+Shift+V` | `⌘C` / `⌘V` |
| Next / previous tab (wraps) | `Ctrl+Tab` / `Ctrl+Shift+Tab` | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Find | `Ctrl+Shift+F` | `⌘F` / `⌘⇧F` |
| Previous / next command | `Ctrl+Shift+←` / `Ctrl+Shift+→` | `⌘⇧←` / `⌘⇧→` |
| Duplicate session | `Ctrl+Shift+D` | `⌘⇧D` |
| Close view | `Ctrl+Shift+W` | `⌘W` / `⌘⇧W` |
| Reopen last closed view | `Ctrl+Shift+T` | `⌘⇧T` |

Expand **键盘快捷键** (Keyboard shortcuts) in **终端操作** (Terminal actions) or **设置 → 终端** (Settings → Terminal). On Mac, use `⌘/` for shortcut help, `⌘N` for a new connection and `⌘T` for a new terminal. Find, Save and Close follow the current focus.

**Review a paste.** A single line goes straight to the prompt. Multiple lines or a trailing newline open an editable dialog. Check the text, adjust line endings or convert tabs to spaces. Choose **粘贴** (Paste) to send the whole block, or `Esc` to cancel. The shell may run commands immediately. **逐行发送** (Send line by line) presses Enter after every line, including the last, at 150 ms intervals. It does not wait for commands to finish. **停止发送** (Stop sending) cancels only the remaining lines.

**Split the view.** Right-click a second tab to pair it with the active one. Choose **水平拆分视图** for side-by-side terminals or **垂直拆分视图** to stack them. The shortcuts are `Alt+W` followed by `Alt+H` or `Alt+V`, respectively. With one tab, splitting opens a second terminal on the same server. **退出分屏** (Exit split view) keeps both tabs open.

**Close a view.** Right-click a tab to close it, the other tabs, all tabs to its right or all tabs. Closing a view can interrupt foreground work in that terminal. Reopening starts a fresh shell without restoring processes or replaying commands.

**平均延迟** (Average latency) in the bottom bar shows the active SSH connection’s average round-trip time. It uses up to five recent valid samples, taken roughly every five seconds. A dash means no reading is available.

Submit the job using your cluster’s usual procedure and keep the job ID returned by the scheduler.

In **设置 → 终端**, **终端读屏** (Terminal screen reader support) follows the system by default. Only the active split pane provides live output to the screen reader. Use **终端操作 → 回看输出** (Terminal actions → Review output) for a read-only snapshot and **刷新输出** (Refresh output) for a new snapshot. Reviewing output sends no commands to the server.

## 4. Monitor calculations

1. Open **任务中心 → 添加任务** (Task Center → Add task) and choose a server. To link a Slurm or LSF job, select it from the queue or enter its ID and click **查询作业** (Look up job). You can also monitor a directory without a scheduler.
2. Set **远程计算目录** (Remote calculation directory) to the folder where the program writes its output. For example, if a script changes into `run01` before writing `OUTCAR`, select `run01`. Choose **计算类型** (Calculation type). For several runs, select their parent folder and click **扫描计算目录** (Scan calculation directories). Check each suggested folder and choose a type if several match.
3. Click **加入监控** (Start monitoring). This tracks an existing calculation without submitting another job. Click the task name for progress and plots, or the job ID for nodes, elapsed time and submission directory. Drag the divider to resize the details pane.

**监控** (Monitored) counts directories you add. Click the job ID heading to change the default descending order. Directories without a job ID always come last. Expand a parent job to see individual directories or array elements.

**在算** (Running) and **排队** (Queued) count visible parent jobs on each server, including jobs from other accounts. A parent counts once per list and can appear in both when some elements are running and others are queued. Unlinked directories and Notion entries stay in their respective views and do not count toward scheduler totals.

Hover over a task name for its path, calculation type and collection time. Click **显示详细列** (Show detailed columns) beside the status filter to see more. Drag column dividers to resize them, or double-click to reset. In a narrow window, job IDs move below the status and the detail pane shows readings that no longer fit in the list.

![Jobs, maximum force and step timing beside the file manager in a narrow window](./images/compact-422.png)

### Choose what to monitor

| Calculation type | Where to look and what to check |
| --- | --- |
| VASP | Select the directory with `OUTCAR` or `OSZICAR`. Check force, electronic convergence and time per electronic step as described below. |
| KMC · 通用动力学 | Select the folder with `step_rec_*.dat` containing `time_s` and `n_step_tot`. Compare steps completed in this run with simulated time. A remaining-time estimate needs a known target and a sufficiently stable step rate. |
| eKMC · 结构演化 | Use the same KMC files to track changes in low-coordination and surface atom counts, along with Pt jumps. |
| rKMC · 反应动力学 | Follow CO₂ event counts and events per simulated second. This rate has no active-site normalization. Zero events alone cannot establish that a run has stalled. |
| GPUMD | Check `thermo.out` for temperature, kinetic and potential energy, pressure and cell volume. Use the output interval in `run.in` when checking estimated steps. |
| NEP | In the training directory containing `loss.out`, compare training and test errors as well as generation and total loss. |
| MC / Basin Hopping | Use the job log for search steps and acceptance rates by worker. Check `mc_traj_worker_*.xyz` for accepted structures and `global_best.xyz` for the reported best structure. |
| 批量优化 (Batch optimization) | Select the job log directory to see processed, converged, unconverged and failed counts. `energy_ranking.csv` covers converged structures only. |

If logs and results are in separate folders, you can add both directories to the same job. For a KMC run, **编辑任务 → 计算类型** (Edit task → Calculation type) lets you switch between KMC, eKMC and rKMC while keeping the job link and history.

For KMC, eKMC and rKMC, open **更多指标** (More metrics) for additional curves. In narrow windows, use the menu beside **进展** (Progress). If the time estimate is missing, click the question mark next to the step count to see why.

### Assess VASP progress

Click a task to open **进展** (Progress), then choose **最大力** (Maximum force), **能量** (Energy) or **电子收敛** (Electronic convergence). At ionic step 25 in this simulated Pt(111) · CO calculation, the maximum force is 0.042 eV/Å, still 40% above the 0.030 eV/Å target. Check the values even when the curve looks close to the centered dashed line.

![The last five ionic steps with step 25 selected and compared with the threshold](./images/near-five.png)

Switch from **全程** (Full run) to **最近 5 步** (Last five steps) to zoom in. Missing steps stay blank. Focus the chart with `Tab`, read each point with `←` or `→`, and jump to the first or last point with `Home` or `End`. Press `Enter` or click the table icon for a snapshot of the data. Press `Esc` to close it. The information button opens a trend summary.

| Calculation | What to check first |
| --- | --- |
| Geometry optimization | For negative `EDIFFG`, check whether the maximum force falls below the magnitude of the threshold. For positive `EDIFFG`, follow the free-energy change between successive ionic steps. Confirm convergence from the VASP termination message. |
| Static single point | Check electronic convergence against `EDIFF`. Reported forces provide context but cannot establish electronic convergence. |
| Molecular dynamics | Track temperature, completed steps and simulated time. Compare the temperature trend with the target where applicable. |

To verify forces, look for `FORCES: max atom, RMS` in `OUTCAR`. The first value is the maximum force in eV/Å.

**电子步用时** (Electronic step time) shows `real time` from the latest complete `LOOP:` entry in `OUTCAR`. With at least two samples, hover over the timing or expand **日志 → 收敛与单步耗时** (Logs → Convergence and step times) to see the average for up to five recent electronic steps.

### Optional read-only Notion sync

If your group tracks submissions in Notion, prepare a data source with these exact property names and types. Use `任务名称` (Title), `提交服务器`, `作业号` and `运行目录` (Text), and `最近状态` (Select). ResearchSSH reads rows where `最近状态` is `运行中` (Running).

1. Give a Notion internal integration read access to the database. In Notion, open **Manage data sources** and copy the data source ID (UUID). The database page and view have different IDs.
2. In **任务中心 → Notion**, enter **数据源 ID** (Data source ID) and paste the integration token into **访问令牌** (Access token). The token stays in the current session by default. Choose a sync interval or manual sync, then click **验证并同步** (Verify and sync).
3. **尚未同步** (Not synced yet) appears before the first sync. Check the time and record count after syncing. If there are running entries, select **Notion** in the task list. If a sync fails, check the cache label and the last successful sync time. Sync alone opens no SSH sessions and leaves the Notion table unchanged.

Click a task name for monitored progress or scheduler details. Use the note icon for the original entry. If only the Notion entry exists, open its details to prefill a monitoring task. Once the server and absolute remote path are confirmed, click the folder or terminal icon to connect and open the directory without saving a monitoring task.

## 5. Review results and remove records

Finished runs stay in **监控** (Monitored). Filter by **完成** (Completed) to find completed runs. Check convergence separately, even when the scheduler reports a normal exit. To check the final output after reconnecting, open the task and click **立即采集** (Collect now). In **结果对比** (Compare results), select up to 12 runs of the same calculation type to compare parameters, results and curves or export a CSV. Check parameter differences and missing values before comparing. Select a legend entry to isolate one run, then select it again to show all runs.

If you resubmit in the same directory, choose **更多任务操作 → 编辑任务** (More task actions → Edit task) to link the new job. **Opening a terminal, browsing files or downloading from a historical run accesses the current remote directory.** Verify which run produced the files before using them.

| Action | What it removes |
| --- | --- |
| Trash icon on a monitored task | Permanently removes local records and curves for all runs of that task. Remote jobs keep running and remote files remain intact. |
| Transfer queue | **移除传输记录** (Remove transfer record) removes only the local entry. Confirming **放弃续传** (Discard partial transfer) clears the saved progress and its temporary file. |
| File manager → **永久删除远程文件** (Permanently delete remote file) or equivalent for folders and links | Permanently deletes the selected remote files, empty folders or symbolic links after confirmation. Deleting a link leaves its target intact. |

## 6. Settings and troubleshooting

Open **设置** (Settings) at the bottom right or press `⌘,` on Mac.

- **外观** (Appearance) supports 90%–150% interface zoom and independent text scaling up to 200%. If the window is too small, zoom temporarily decreases and returns as you enlarge it. Adjust the terminal font separately under **终端** (Terminal).
- **通知与后台** (Notifications and background) hides names, accounts and paths in completion notifications by default. Enable **在系统通知中显示服务器和任务名称** to show server and task names. Click a notification to open that run or view a batch of completed runs.

**Move to another computer.** Use **设置 → 配置迁移 → 导出配置** (Settings → Configuration migration → Export configuration) to save a copy of `Research.json`, then choose **导入配置** (Import configuration) on the new computer. ResearchSSH also maintains a copy in its local data folder. It includes connections, groups, adapter IDs, proxies, jump hosts, authentication methods, key paths, monitored tasks and preferences. Keep this file private. Addresses, usernames and notes are stored in plain text.

Importing adds connections and tasks and updates global settings. Groups with matching names keep their local routing rules. Check the new computer's adapters and key paths. Transfer keys separately, supply passwords as needed and verify host fingerprints again. The file excludes passwords, private key contents, passphrases, host fingerprints and calculation history.

| Problem | First checks |
| --- | --- |
| The crosshair cannot locate the current directory | Check that the terminal and file manager use the same server. Run `pwd` in the terminal, wait for the full path, then click the crosshair again. |
| A job is missing | Clear the search and job name prefix. Check the server and status filters. For query errors, open **全部作业 → 诊断** (All jobs → Diagnostics) and verify the scheduler and command directory. |
| **等待日志** (Waiting for logs) or unchanged readings | Check the actual output path, read permissions and last write time. After reconnecting, select **立即采集** (Collect now) to read the latest output. |
| Keystrokes echo slowly | Check **平均延迟** (Average latency) for the active server. If a large transfer on the same connection has a pause button, pause it and check whether responsiveness improves. Then check the network and remote host load. |
