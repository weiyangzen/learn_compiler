# Research: sources/perfetto/include/perfetto/base/proc_utils.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/proc_utils.h`
- Declares `PlatformProcessId` and inline `GetProcessId()` for Fuchsia, Windows, and POSIX. It avoids `windows.h` by forward-declaring `GetCurrentProcessId`.
- Integration is a lightweight cross-platform process-ID abstraction. Risk is mostly type variance: Fuchsia uses `zx_handle_t`, Windows widens to `uint64_t`, POSIX uses `pid_t`.
