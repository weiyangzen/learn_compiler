# Research: sources/sysprof/src/libsysprof/sysprof-perf-event-stream.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-perf-event-stream.c`
Purpose: opens perf events locally or through sysprofd, mmaps ring buffers, polls them with a custom `GSource`, and dispatches decoded events to a callback. Important symbols/config: `_perf_event_open()`, `_sysprof_perf_event_attr_to_variant()`, `sysprof_perf_event_stream_flush()`, timer-like `SysprofPerfEventSource`, active property, `N_PAGES 32`. Dependencies: perf syscalls/ioctl/mmap, GIO D-Bus FD passing, libdex futures, atomics or memory barriers. Integration: reused by sampler and scheduler-details instruments as the perf transport layer. Risks/study notes: source is readiness-time driven rather than reading directly from an fd source, so timeout tuning affects latency/loss; callback is invoked for selected event types only and lost-records feed adaptive backoff; direct ring-buffer parsing assumes local endianness and exact record composition.
