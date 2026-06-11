# Research: sources/sysprof/src/libsysprof/sysprof-network-usage.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-network-usage.c`
Purpose: instrument that samples `/proc/net/dev` and writes combined/per-interface RX/TX byte counters into the capture. Important symbols/config: `DeviceUsage`, `Record`, `sysprof_network_usage_record_fiber()`, 0.5s polling via `dex_timeout_new_usec()`, counter definitions through `sysprof_capture_writer_define_counters()/set_counters()`. Dependencies: libdex async I/O, `line-reader-private.h`, recording writer access, `/proc/net/dev` text layout. Integration: contributes network throughput counters during recording. Risks/study notes: fixed 8 KiB read buffer may truncate many-interface systems; later code assumes at least one device (`first = &g_array_index(devices, 0)`); parsing ignores `sscanf()` result validation.
