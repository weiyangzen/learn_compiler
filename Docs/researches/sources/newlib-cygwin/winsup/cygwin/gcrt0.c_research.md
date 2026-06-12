# Research: sources/newlib-cygwin/winsup/cygwin/gcrt0.c

## Purpose
Initializes gprof-style profiling support for binaries linked with `-pg`. It starts profiling early via a constructor and registers cleanup to write profiling data at exit.

## Important APIs/Data Structures
The exported constructor `_monstartup` calls `monstartup` with the `__eprol` and `etext` text range symbols and registers `_mcleanup` with `atexit`. `called` guards against repeated initialization when profiled DLLs also link profiling startup code.

## Control Flow
At load/startup time, the constructor runs once, invokes `monstartup((size_t)&eprol, (size_t)&etext)`, and registers `_mcleanup`. Inline assembly switches to `.text` and defines the `__eprol` label used as the profiling low-PC marker.

## Dependencies
This file depends on `gmon.c` for `monstartup` and `_mcleanup`, libc `atexit`, and linker-provided `etext`. It conditionally includes `_bsd_types.h` for MinGW compatibility.

## Integration Points
The compiler/linker profiling flow pulls this startup into profiled programs. `gmon.c` consumes the text bounds to allocate counters and later writes `gmon.out`.

## Risks
Incorrect text boundary symbols lead to unusable profiling histograms. Multiple initialization must remain suppressed because repeated `monstartup` calls can leak or corrupt profiling buffers. Constructor ordering matters for very early process startup.

## Test/Build Signals
Build with `-pg`, run a small profiled program, and verify `gmon.out` creation through `_mcleanup`. Build signals include successful resolution of `etext`, `__eprol`, `monstartup`, and `_mcleanup`.
