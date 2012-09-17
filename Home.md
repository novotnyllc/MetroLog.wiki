Principles
===
Configuration

Windows Store apps
---
Recommendations are that you configure the [[WindowsStoreAppCrashHandler]], and set-up the `[[SQLiteTarget]]`. The `SQLiteTarget` has a routine that allows you to read previously written log files, package them as a Zip file and then share them over the Share charm.

Targets
===
`DebugTarget` - 

`EtwTarget` -

`[[FileSnapshotTarget]]` - this target will create a single file per log event. By default, the standard configuration will create one of these for ERROR and FATAL levels. Errors are written to `~/LocalState/MetroLogs`. (Windows Store apps only.)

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