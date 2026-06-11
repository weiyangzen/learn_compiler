# Research: sources/sysprof/src/libsysprof/sysprof-process-info-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-process-info-private.h`
Purpose: private boxed record for per-process symbolization/runtime state. Important symbols/config: pointers to `SysprofAddressLayout`, `SysprofMountNamespace`, `SysprofSymbolCache`, fallback/shared/current symbols, thread `EggBitset`, pid, exit time, and inline `sysprof_process_info_seen_thread()`. Dependencies: address-layout, mount-namespace, symbol-cache private headers, `eggbitset`. Integration: shared context passed into symbolizers and process-tracking code. Study note: thread tracking is set-based and only records positive tids.
