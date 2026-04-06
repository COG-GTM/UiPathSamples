# File Added to Folder - Power Automate Desktop (Robin) Migration

> Migrated from the UiPath sample: [`FileAddedToFolder/`](../../FileAddedToFolder/)

## Overview

This Power Automate Desktop flow monitors a folder (`%Documents%\Monitor`) for new files. When files appear, it moves each one into a `Processed` subfolder, automatically resolving duplicate file names by appending a numeric suffix (e.g., `report(1).pdf`). After each batch of files is processed, the operator is prompted to continue or stop monitoring.

## How to Import

1. Open **Power Automate Desktop** on a Windows machine.
2. Create a new flow (or open an existing one).
3. Switch to the **Robin editor** (code view) by clicking the `{ }` toggle in the flow designer toolbar.
4. Paste the entire contents of [`FileAddedToFolder.robin`](./FileAddedToFolder.robin) into the editor.
5. Save the flow.

## What the Flow Does

| Step | Description |
|------|-------------|
| **Configuration** | Resolves the user's Documents folder and builds `Monitor` and `Monitor\Processed` paths. |
| **Initialization** | Creates both directories if they do not already exist. |
| **Polling loop** | Every 5 seconds, checks for files in the monitored folder. |
| **Process files** | For each file found, moves it to the `Processed` subfolder. If a file with the same name already exists, appends `(1)`, `(2)`, etc. |
| **Operator prompt** | After processing a batch, shows a Yes/No dialog: *"Keep monitoring for file changes?"* Choosing **No** ends the flow. |

## Migration Notes (UiPath &rarr; Power Automate Desktop)

### Key Differences

| Aspect | UiPath Original | PAD Robin Migration |
|--------|----------------|---------------------|
| **File monitoring** | Event-driven `MonitorEvents` with `FileChangeTrigger` (fires on file creation) | Polling loop with `Folder.GetFiles` every N seconds (PAD Robin has no native file-system event trigger) |
| **Timeout handling** | `InvokeWorkflowFile` with a 1-minute timeout; `TimeoutException` caught in a Try-Catch | Not needed &mdash; polling loop naturally cycles without a timeout concept |
| **Sub-workflows** | Four `.xaml` files (`Main`, `WaitForFilesToBeAdded`, `ProcessAddedFiles`, `MoveFile`) | Single `.robin` file using `LABEL`/`GOTO` for flow control |
| **Environment variable expansion** | `Environment.ExpandEnvironmentVariables("%userprofile%")` | `Folder.GetSpecialFolder` action resolves Documents path directly |
| **Notifications** | `WriteLine` to UiPath Output panel | `Display.ShowNotificationMessage` toast per file |
| **Duplicate resolution** | Custom While loop incrementing a counter and rebuilding the path | Same logic ported to Robin `LOOP WHILE` |

### What Was Preserved

- Core behavior: monitor &rarr; detect &rarr; move &rarr; prompt operator
- Duplicate file-name resolution with `(N)` suffix
- Operator Yes/No dialog to continue or stop
- Automatic directory creation on first run

### What Changed

- **Polling vs. events**: The UiPath original uses a `FileChangeTrigger` that fires instantly when a file is created. PAD Robin does not expose an equivalent event-driven file watcher, so the migration uses a 5-second polling interval instead. You can adjust `PollIntervalSeconds` at the top of the script.
- **Single file**: All logic consolidated into one Robin file instead of four UiPath XAML workflows.
- **No Try-Catch wrapper**: The UiPath flow used a Try-Catch with a 1-minute timeout to periodically re-prompt the operator even when no files appeared. The Robin version achieves the same effect through its polling loop &mdash; the operator is only prompted after files are actually processed.

---

## Manual Steps Required by the Operator

| # | Step | When | Details |
|---|------|------|---------|
| 1 | **Install Power Automate Desktop** | Before first run | Download from [https://go.microsoft.com/fwlink/?linkid=2102613](https://go.microsoft.com/fwlink/?linkid=2102613). Requires Windows 10/11. |
| 2 | **Import the Robin script** | Before first run | Follow the "How to Import" section above. |
| 3 | **Adjust the polling interval** (optional) | Before first run | Edit `PollIntervalSeconds` (default: 5) at the top of the script if a different cadence is desired. |
| 4 | **Adjust folder paths** (optional) | Before first run | By default the flow monitors `%Documents%\Monitor`. To change this, edit `FolderToMonitor` and `ProcessedFilesFolder` variables. |
| 5 | **Run the flow** | Each time monitoring is needed | Click **Run** in Power Automate Desktop. The flow will create the directories automatically if they don't exist. |
| 6 | **Respond to the "Keep monitoring?" dialog** | After each batch of files is processed | Click **Yes** to continue or **No** to stop the flow. |
| 7 | **Drop files into the monitored folder** | While the flow is running | Place files into `%Documents%\Monitor`. They will be moved to `%Documents%\Monitor\Processed` within the polling interval. |

> **Note**: No credentials, API keys, or external service connections are required. The flow operates entirely on the local file system.
