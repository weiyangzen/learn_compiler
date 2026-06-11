# Research: sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.c`
- Purpose: per-process live unwind helper built on `elfutils` (`Dwfl`, `Elf`) and Linux `pidfd`/`/proc` state.
- Important symbols:
  - `SysprofLiveProcess` stores process identity, pidfd, root path, lazily built `Dwfl`, and attached executable `Elf`.
  - `SysprofUnwinder` plus thread callbacks implement one-thread synthetic unwinding from sampled registers/stack on x86/x86_64 only.
  - `sysprof_live_process_find_elf()` resolves module paths relative to `/proc/<pid>/root/...`.
  - `sysprof_live_process_add_map()` invalidates cached DWFL/ELF so mappings are re-read on next unwind.
- Dependencies: Linux pidfd/perf headers, elfutils (`libelf`, `libdwelf`, `libdwfl`), GLib, sysprof capture types.
- Integration role: backing engine for `SysprofLiveUnwinder` when upgrading raw sampled stacks into richer user-space traces.
- Risks:
  - architecture support is effectively x86/i386 only; all other targets return zero unwound frames.
  - `callbacks.debuginfo_path` is allocated as `char **`, but finalizer frees it with plain `g_free`, not deep free.
  - unwinding relies on exact register ordering assumptions from perf/x86 ABI.
- Study notes: unwinder falls back cleanly by returning 0 frames, allowing caller to keep original sampled addresses.
