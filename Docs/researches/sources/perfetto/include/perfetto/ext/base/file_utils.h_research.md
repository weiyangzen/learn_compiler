# Research: sources/perfetto/include/perfetto/ext/base/file_utils.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/file_utils.h`
- Large cross-platform file/path utility API: read/write wrappers, open/close, mkdir/rmdir, basename/dirname, recursive file listing, permission setting, file size, and Linux-only file-creation watching with `LinuxFileWatch`.
- Integration spans low-level IO, platform-handle normalization, and task-runner-based inotify callbacks. Risks: semantics vary across blocking/nonblocking handles and OSes, many functions return `Status`/`optional` instead of throwing, and watcher support is intentionally limited to Linux/Android filesystems.
