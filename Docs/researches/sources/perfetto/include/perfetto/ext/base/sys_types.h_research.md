# Research: sources/perfetto/include/perfetto/ext/base/sys_types.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/sys_types.h`
Purpose: portability header for common Unix-style types and constants missing on Windows. Important symbols/config: Windows typedef shims for `uid_t`, `gid_t`, `pid_t`, `ssize_t`; Android AID constants; `MachineID`, `kDefaultMachineID`, `kInvalidUid`, and `kInvalidPid`. Integration role: normalizes type availability across the codebase. Study note: it is foundational for IPC and socket credential APIs.
