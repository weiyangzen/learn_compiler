# Research: sources/newlib-cygwin/libgloss/mep/mep-gmon.c

## Purpose
Provides gprof-style call-graph profiling runtime for MeP.

## Important APIs/Data Structures
Defines `monstartup`, `moncleanup`, and `__mep_mcount_2`. Uses profiling buffers `froms`, `tos`, `sbuf`, address bounds `s_lowpc`, `s_highpc`, `s_textsize`, and gmon constants like `GMONVERSION`, `HISTFRACTION`, `HASHFRACTION`, and `ARCDENSITY`.

## Control Flow
`monstartup` sizes and allocates profiling buffers, enables profiling state, and prepares histogram/call-graph data. `__mep_mcount_2` records call arcs during instrumented function entry. `moncleanup` writes `gmon.out`-style data.

## Dependencies
Depends on `sbrk`, file I/O, `profil`-style sampling support, newlib headers, and linker symbols `_start` and `_etext`.

## Integration Points
Used when MeP programs are built with profiling options that emit mcount calls.

## Risks
Buffer sizing depends on text address ranges and can fail on small heaps. File output may be unavailable. The mcount path is performance-critical and global-state-heavy.

## Test/Build Signals
Profiling builds should link, run, and produce parseable gprof output. Low-memory tests should hit the no-space diagnostic path cleanly.
