# Research: sources/ninja/src/build_log.cc

## Purpose

`build_log.cc` implements Ninja's `.ninja_log` persistence. It records command hashes, start/end timing, and output mtimes, loads previous log state, compacts redundant or dead entries, and restats outputs on request.

## Important APIs/Data Structures

- `BuildLog::LogEntry` stores output path, command hash, start time, end time, and mtime.
- `BuildLog::entries_` maps output paths to owned `LogEntry` objects.
- `LineReader` reads large log files with a fixed 256 KiB buffer and handles partial long lines.
- Version constants define current and oldest supported log format version.
- `BuildLogUser::IsPathDead()` is used during recompaction to drop outputs no longer in the manifest.

## Control Flow

`OpenForWrite()` optionally recompacts first, then records the target path without opening until needed. `RecordCommand()` evaluates the edge command, hashes it, updates one log entry per output, opens the file lazily, writes each entry, and flushes. `Load()` reads the file, validates the version header, parses tab-separated records, keeps only the latest record per output, and marks the log for recompaction when version or redundancy thresholds require it. `Recompact()` writes current live entries to a temporary file and replaces the original. `Restat()` rewrites the log while updating selected or all output mtimes from a `DiskInterface`.

## Dependencies

The implementation depends on file I/O, errno handling, platform unlink/replace utilities, `rapidhash`, graph edge command evaluation, disk interfaces, metrics, and timestamp types. It uses `SetCloseOnExec()` to keep the log descriptor out of child processes.

## Integration Points

`Builder::FinishCommand()` records commands after successful edges. `DependencyScan` consults loaded log entries to decide whether command lines changed. Ninja tools such as `recompact` and `restat` call the maintenance methods.

## Risks

The parser silently skips malformed or overlong lines, which favors robustness but can discard history. Version mismatches delete the log and trigger rebuilds. Append-mode behavior has Windows-specific handling. Recompaction and restat rely on `ReplaceContent()` being atomic enough for the platform. Hash collisions are possible in theory and would affect command-change detection.

## Test/Build Signals

`build_log_test.cc` covers write/read, signatures, duplicate entries, truncation, version handling, spaces, duplicate headers, long lines, multi-output edges, restat, and recompaction. `build_log_perftest.cc` measures load performance for large logs.
