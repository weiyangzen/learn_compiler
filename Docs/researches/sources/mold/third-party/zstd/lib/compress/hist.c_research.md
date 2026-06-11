# Research: sources/mold/third-party/zstd/lib/compress/hist.c

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/compress/hist.c`
Purpose: histogram/counting primitives for byte-frequency analysis, with simple and workspace-accelerated implementations.

Important symbols/configuration:
- Public entry points:
  - `HIST_isError()`
  - `HIST_add()`
  - `HIST_count_simple()`
  - `HIST_countFast_wksp()`
  - `HIST_count_wksp()`
  - optional wrappers `HIST_countFast()` / `HIST_count()` when unused functions are enabled
- Internal engine:
  - `HIST_count_parallel_wksp()` uses four 256-entry intermediate tables.
- Heuristics:
  - source sizes `< 1500` use the simple counter.
- Input-check mode enum:
  - `trustInput`
  - `checkMaxSymbolValue`

Dependencies:
- `mem.h` for `BYTE`, `MEM_read32`, `ZSTD_memmove`
- `debug.h` for assertions/logging
- `error_private.h` for `ERROR`
- `hist.h` for declarations and workspace constants

Integration role:
- Feeds entropy encoders with symbol frequencies.
- Shared by both FSE and HUF compression paths.
- Workspace versions avoid large stack allocations and improve throughput on larger inputs.

Risks:
- “Fast” variants assume input bytes do not exceed `*maxSymbolValuePtr`; violating that contract can segfault or corrupt memory.
- Workspace must be 4-byte aligned and sufficiently large.
- `HIST_count_parallel_wksp()` assumes byte alphabet and fixed 256-sized temporary counters.

Study notes:
- This file is performance plumbing: same logical result, different counting strategies.
- The striped four-counter approach is specifically about better OoO CPU utilization under repeated-byte distributions.
