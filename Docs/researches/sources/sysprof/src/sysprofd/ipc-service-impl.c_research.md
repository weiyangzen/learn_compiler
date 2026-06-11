# Research: sources/sysprof/src/sysprofd/ipc-service-impl.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/ipc-service-impl.c`
- Purpose: main privileged D-Bus service implementation for perf-event access, `/proc`/`/sys` reads, process listing/info, CPU governor control, and `perf_event_paranoid` control.
- Important symbols/configuration: handlers `handle_list_processes`, `handle_get_proc_file/fd`, `handle_perf_event_open`, `handle_get_process_info`, `handle_set_governor`, `handle_set_paranoid`; Polkit authorization is enforced in `g_authorize_method`.
- Dependencies/integration: wraps helper functions from `helpers.c`, generated `IpcServiceSkeleton`, Unix FD passing, `/sys/devices/system/cpu/*/cpufreq`, and `/proc/sys/kernel/perf_event_paranoid`.
- Risks/study notes: governor availability is checked with `strstr()`, so partial-name matches are possible; proc-file IPC methods expose only `/proc` and `/sys`; file writes truncate and rewrite in a single shot, appropriate for sysfs knobs but without fsync/retry logic.
