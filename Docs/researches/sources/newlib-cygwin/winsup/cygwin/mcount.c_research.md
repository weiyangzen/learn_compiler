# Research: sources/newlib-cygwin/winsup/cygwin/mcount.c

## Purpose
`mcount.c` records call-graph arcs for profiling builds. Instrumented functions enter `mcount`, which updates global `gmon` structures mapping caller PCs to callee PCs and traversal counts.

## Important APIs/Data Structures
- `_MCOUNT_DECL(size_t frompc, size_t selfpc)` defines the machine-dependent `_mcount` body.
- `MCOUNT` emits the actual architecture-specific `mcount` entry point through profiling headers.
- `_gmonparam` is the global profiling state.
- `struct gmonparam` supplies `state`, `lowpc`, `textsize`, `hashfraction`, `froms`, `tos`, and `tolimit`.
- `struct tostruct` entries store `selfpc`, `count`, and linked-list `link` fields.

## Control Flow
The function atomically changes profiling state from `GMON_PROF_ON` to `GMON_PROF_BUSY`; if profiling is off or already busy, it returns. It normalizes `frompc` relative to `lowpc` and rejects callers outside the profiled text range. It indexes `froms` using either the compile-time `HASHFRACTION` fast path or runtime `hashfraction`. If no arc exists, it allocates the next `tos` slot, initializes it, and links it from `froms`. If the head arc matches `selfpc`, it increments the count. Otherwise it scans the chain, allocating a new head entry on miss or moving a found entry to the head after incrementing. Normal completion restores `GMON_PROF_ON`; overflow sets `GMON_PROF_ERROR`.

## Dependencies
- `gmon.h` defines profiling structures, constants, and `MCOUNT` macros.
- `winsup.h` supplies Windows atomic operations such as `InterlockedCompareExchange` and `InterlockedExchange`.
- `<sys/types.h>` and optionally `<sys/param.h>` provide basic BSD-style types.
- Machine profiling headers behind `MCOUNT` supply the assembly/C entry wiring.

## Integration Points
- Called by compiler-inserted profiling hooks for functions built with profiling instrumentation.
- Feeds `gmon` output generation by maintaining caller-to-callee arc counters.
- Integrates with Cygwin thread safety by using atomic state transitions to avoid recursive or concurrent updates.

## Risks
- Profiling is globally serialized; concurrent calls while busy are dropped rather than queued.
- `tos[0].link` acts as the allocation cursor, so corruption there breaks the whole arc table.
- Text-range filtering can discard unusual callers such as signal trampolines.
- Overflow permanently switches profiling to error state.

## Test/Build Signals
- Profiling builds should link the machine-defined `MCOUNT` symbol and update `_gmonparam`.
- Stress tests should exercise many distinct call arcs until near `tolimit`.
- Multi-threaded profiling should avoid recursive corruption and should show expected sampling loss only when busy.
- Output validation should confirm common arcs move to the front and counts increment correctly.
