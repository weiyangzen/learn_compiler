# Research: sources/valgrind/cachegrind/cg_main.c

## Purpose
`cg_main.c` is the Cachegrind tool implementation excluding architecture-specific cache discovery. It instruments VEX IR, records per-source-line instruction/cache/branch counts, handles client requests, writes `cachegrind.out.*`, and prints final summaries.

## Important APIs/Data Structures
- Options: `--cachegrind-out-file`, `--cache-sim`, `--branch-sim`, and `--instr-at-start`.
- `LineCC` stores per-file/function/line counters for `Ir`, `Dr`, `Dw`, `Bc`, and `Bi`.
- `InstrInfo` records instruction address/length and points to its owning `LineCC`.
- `SB_info` stores per-superblock `InstrInfo` arrays and is tracked in `instrInfoTable`.
- `Event` and `CgState` buffer pending instruction, data, and branch events during IR instrumentation.
- Included modules `cg_sim.c` and `cg_branchpred.c` provide cache and branch simulation helpers.

## Control Flow
During initialization, Cachegrind registers Valgrind tool callbacks and creates ordered sets for line counters, superblock info, and interned strings. `cg_instrument()` copies incoming IR, creates an `InstrInfo` for each `IMark`, buffers instruction/data/branch events, merges adjacent events where possible, emits helper calls, and flushes before exits and block end. Runtime helpers update counters and optional simulators. On translation discard, `cg_discard_superblock_info()` removes stale metadata. On finish, `fprint_CC_table_and_calc_totals()` writes the cachegrind file and `cg_fini()` prints human-readable totals.

## Dependencies
It depends heavily on Valgrind public tool APIs for IR manipulation, debug info lookup, ordered sets, translation invalidation, command-line parsing, client requests, and file output. It also depends on `cachegrind.h`, `cg_arch.h`, and directly included `cg_sim.c`/`cg_branchpred.c`.

## Integration Points
This file is registered through `VG_DETERMINE_INTERFACE_VERSION(cg_pre_clo_init)`. It is the consumer of `cachegrind.h` client requests, the producer of files read by `cg_annotate`, `cg_diff`, and `cg_merge`, and the caller of cache configuration in `cg_arch.c`.

## Risks
- Instrumentation assumes guest and host word sizes match.
- Event merging improves performance but can affect exception-precise accounting for memory references.
- Data accesses larger than the minimum line size are truncated for simulation to avoid multi-line assertions.
- Instrumentation toggling discards translations and relies on discard callbacks seeing the old `instr_enabled` state.
- Output grouping depends on debug-info availability and stable file/function strings.

## Test/Build Signals
Strong signals are successful Cachegrind runs with each option combination, valid `cachegrind.out.%p` files, correct client-request start/stop behavior with `--instr-at-start=no`, no stale superblock assertions during translation discard, and expected `Ir`, cache miss, and branch totals on small deterministic programs.
