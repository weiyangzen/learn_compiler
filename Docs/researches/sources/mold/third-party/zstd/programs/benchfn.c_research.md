# Research: sources/mold/third-party/zstd/programs/benchfn.c

Source group: `group-007447-0458aa7b6c34`
Grouped report: `Docs/researches/groups/group-007447-0458aa7b6c34_research.md`

## `sources/mold/third-party/zstd/programs/benchfn.c`
Purpose: generic benchmarking helper implementation for timing arbitrary functions over one or more blocks, with optional initialization, per-block result capture, and timed repeated runs.

Important symbols/configuration:
- Core API implementations: `BMK_benchFunction()`, `BMK_benchTimedFn()`, lifecycle for `BMK_timedFnState_t`.
- Internal state fields track total time budget, per-run budget, best observed run, adaptive loop count, and a stored `coolTime` timestamp.
- Error/result helpers use opaque tagged union style through `BMK_runOutcome_t`.
- Debug-only reporting macros and `CONTROL()` abort on invariant violations.

Dependencies:
- Standard: `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Internal: `timefn.h` for timing primitives and `benchfn.h` for types/prototypes.

Integration role:
- Shared utility for zstd program benchmarking/CLI measurement code; it abstracts the timing policy away from codec-specific logic.
- Designed for functions with zstd-like signatures `(src, srcSize, dst, dstCapacity, payload)` and error-check callbacks.

Risks:
- `BMK_extract_runTime()` and `BMK_extract_errorResult()` abort if called on the wrong outcome kind.
- First benchmark loop is special: only loop 0 populates `blockResults`, validates errors, and accumulates `dstSize`; later loops are timing-only.
- `BMK_benchFunction()` zero-fills destination buffers before timing, which may affect cache behavior but appears intentional for warmup/erase.
- `BMK_benchTimedFn()` adapts `nbLoops` heuristically; extremely fast or unstable workloads may produce noisy step changes.
- `coolTime` is initialized/reset but unused in this visible file, suggesting external use or dead state.

Study notes:
- Success/failure is encoded by `error_tag_never_ever_use_directly`; callers are expected to treat the struct as opaque.
- Timed mode seeks roughly `run_ms`-sized measurements but only reports runs above half the run budget to avoid timer-resolution distortion.
- `sumOfReturn` is based on the first loop only; it is a workload result summary, not a cumulative total across `nbLoops`.
