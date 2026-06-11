# Research: sources/sysprof/src/sysprofd/helpers.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/helpers.c`
- Purpose: privileged daemon helper routines for Linux process enumeration, proc/sys file access, perf-event opening, and process-info marshalling.
- Important symbols/configuration: `helpers_list_processes()`, `helpers_perf_event_open()`, `helpers_get_proc_file()/fd()`, `helpers_can_see_pids()`, async process listing, and `helpers_get_process_info(attributes)` producing `aa{sv}`.
- Dependencies/integration: Linux-specific code uses `/proc`, `/sys`, `perf_event_open`, GLib `GTask`, and D-Bus-facing `GVariant` dicts; consumed by `ipc-service-impl.c`.
- Risks/study notes: `helpers_perf_event_open()` whitelists specific vardict keys and rejects type mismatches with `EINVAL`; proc/sys path checks are prefix-based and intentionally restrictive; `helpers_get_process_info()` selectively loads expensive fields like `maps`/`mountinfo`, which can be large.
