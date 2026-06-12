# Research: sources/newlib-cygwin/winsup/cygwin/gmon.c

## Purpose
Implements gprof runtime collection: allocating profiling buffers, enabling/disabling PC sampling, and writing `gmon.out` data at process exit.

## Important APIs/Data Structures
Global `_gmonparam` stores profiling state, low/high pc range, histogram buffer, call-graph `froms` table, and `tos` arc table. Public routines are `monstartup`, `_mcleanup`, and `moncontrol`; `fake_sbrk` wraps `malloc` for buffer allocation.

## Control Flow
`monstartup` rounds the text range, sizes histogram/from/to buffers, allocates and zeroes them, computes the profiling scale, and calls `moncontrol(1)`. `_mcleanup` stops profiling, chooses an output filename based on `GMON_OUT_PREFIX`, writes a `gmonhdr`, histogram counters, and raw call arcs, then closes the file. `moncontrol` toggles the platform `profil` call and updates `_gmonparam.state`.

## Dependencies
The file depends on `gmon.h`, `profil.h`, libc file I/O, `malloc`, `getpid`, and `PROF_HZ`. It contains MinGW guards for headers and pointer-width handling.

## Integration Points
`gcrt0.c` calls `monstartup` and registers `_mcleanup`. Compiler-emitted `mcount`/profiling support consumes `_gmonparam` and its state to collect call graph arcs.

## Risks
Profiling data depends on correct text range scaling and buffer sizing. Output filename construction must fit stack allocation. `fake_sbrk` returns a sentinel cast from `-1`, so pointer-width correctness matters. Failing to stop profiling before writing can corrupt data.

## Test/Build Signals
Compile and run with `-pg`, verify `gmon.out` or `$GMON_OUT_PREFIX.$pid`, and inspect with `gprof`. Tests should include empty `GMON_OUT_PREFIX`, allocation failure behavior, and both 32-bit-style and 64-bit pointer builds where applicable.
