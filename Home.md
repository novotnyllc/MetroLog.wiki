Principles
===
[[Configuration]] - basic configuration instructions.

*Windows Store apps*: Recommendations are that you configure the [[WindowsStoreAppCrashHandler]], and set-up the `[[SQLiteTarget]]`. The `SQLiteTarget` has a routine that allows you to read previously written log files, package them as a text file and then share them over the Share charm.

Targets
===
`DebugTarget` - this target will write log entries to `Debug.WriteLine`. Note: if you're using the NuGet packages, this likely will not work as `Debug.WriteLine` is a no-op call in RELEASE builds. If you want to use this, you'll need to download the code and build a DEBUG version.

`EtwTarget` - this target will write log entries to [[EventTracingForWindows]]. (All platforms.)

`[[FileSnapshotTarget]]` - this target will create a single file per log event. By default, the standard configuration will create one of these for ERROR and FATAL levels. Errors are written to `~/LocalState/MetroLogs`. (Windows Store apps only.)

`[[JsonPostTarget]]` - this target will collect and post log entries as JSON over HTTP. (All platforms.)

`[[FileStreamingTarget]]` -  this target will stream log entries into a single file. (Windows Store apps only.)

`[[SQLiteTarget]]` - this target will stream log entries into a local SQLite database. (Windows Store apps only.)

Base target types
---
[[Target]] - 

SyncTarget - 

AsyncTarget -

BufferedTarget - 

`FileTargetBase` - base class for file targets (Windows Store apps only).

Layouts
===