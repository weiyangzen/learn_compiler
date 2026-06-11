# Research: sources/mold/third-party/zstd/programs/benchfn.h

Source group: `group-007447-0458aa7b6c34`
Grouped report: `Docs/researches/groups/group-007447-0458aa7b6c34_research.md`

## `sources/mold/third-party/zstd/programs/benchfn.h`
Purpose: public interface for the generic benchmarking helper used by zstd program code.

Important symbols/configuration:
- Result types: `BMK_runTime_t`, `BMK_runOutcome_t`.
- Callback typedefs: `BMK_benchFn_t`, `BMK_initFn_t`, `BMK_errorFn_t`.
- Parameter bundle: `BMK_benchParams_t`, carrying block arrays, capacities, optional init/error hooks, and optional `blockResults`.
- Timed benchmarking API: opaque `BMK_timedFnState_t`, creation/reset/free, completion check.
- Static allocation support: `BMK_TIMEDFNSTATE_SIZE`, `BMK_timedFnState_shell`, `BMK_initStatic_timedFnState()`.

Dependencies:
- Only `<stddef.h>`.

Integration role:
- Lets other CLI/benchmark code benchmark arbitrary block-processing functions without knowing internal timing/state layout.
- The shell union provides ABI-like size/alignment reservation for stack/static allocation while hiding the real struct definition in the `.c`.

Risks:
- Opaque-type contract is strict: direct field access is forbidden even though the layout is exposed for stack allocation.
- `BMK_TIMEDFNSTATE_SIZE` is a fixed compile-time contract with the `.c` static-assert check; mismatches would break compilation if the private struct grows too large.
- `dstBuffers`/`dstCapacities` are mandatory even if the benchmarked function ignores them.

Study notes:
- This interface is intentionally generic, but the callback shape matches compression/decompression-style functions well.
- Error handling is delegated to caller-provided `errorFn`, keeping the benchmark framework codec-agnostic.
- Static state allocation is a noteworthy portability pattern: public header publishes only a sufficiently aligned storage shell, while private code validates actual size/alignment at runtime.
