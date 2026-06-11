# Research: sources/perfetto/src/base/file_utils.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/file_utils.cc`
- Purpose: large portability layer for file/handle I/O, directory walking, path splitting, permissions, file size queries, and Linux file-creation watching.
- Important symbols: `Read*`, `WriteAll*`, `CopyFileContents`, `OpenFile`, `OpenFstream`, `ListFilesRecursive`, `ListDirectories`, `Basename`, `Dirname`, `SetFilePermissions`, `GetFileSize`, and `LinuxFileWatch::WatchFileCreation`.
- Dependencies/integration/risks/study notes: this file sits on top of platform hooks, `Status`, `TaskRunner`, `WeakPtr`, and OS APIs. Notable risks: path semantics are hand-rolled and cross-platform; `LinuxFileWatch` only watches parent-dir `IN_CREATE` events, not renames/moves; permission changes are POSIX-only; several helpers mutate or depend on file offsets.
