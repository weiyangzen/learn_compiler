# Research: sources/newlib-cygwin/libgloss/rl78/mcount.c

## Purpose
Implements RL78 gprof-style call-graph profiling support for builds linked with `gcrt0.o`.

## Important APIs/Data Structures
Important functions include `_mcleanup`, `_mcount_internal`, `_monstartup`, `write_call_graph`, `write_gmon`. Data structures include `struct tostruct`, `struct gmonparam`, `struct gmon_hdr`, and `struct gmon_cg_arc_record`, with constants such as `HISTFRACTION`, `HASHFRACTION`, and `GMON_MAGIC`.

## Control Flow
`_monstartup` allocates and initializes profiling tables, `_mcount_internal` records caller/callee arcs during instrumented calls, and cleanup code writes gmon call-graph records.

## Dependencies
Depends on compiler-emitted profiling calls, RL78 startup support from `gcrt0.S`, heap allocation, file write support, and gmon file format expectations.

## Integration Points
Included in RL78 `libsim.a` so profiled programs can collect call graph data through the simulator I/O layer.

## Risks
Profiling table sizing and arc overflow can drop data or abort collection. Instrumentation is invasive and may affect tiny-memory RL78 programs.

## Test/Build Signals
Profiled RL78 programs that produce parseable `gmon.out`-style records validate this file.
