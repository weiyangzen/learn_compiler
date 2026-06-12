# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/gmon.h

## Purpose

`gmon.h` declares the data structures and constants used for `gprof`-style profiling output. It is derived from BSD `gmon.h` and is kept in sync with the Cygwin distribution, with MinGW-specific differences guarded by `__MINGW32__`.

The header defines the profiling file header, histogram and call-arc data structures, profiling state container, and profiling state constants used by runtime profiling support.

## Important APIs and Data Structures

The header provides compatibility macros for profiling instrumentation:

- `__P(x)` defaults to `x` if not already defined.
- `_MCOUNT_CALL`, `_MCOUNT_DECL`, and `MCOUNT` define local instrumentation-related names.
- `extern void mcount(void);` declares the profiler entry hook.

`struct gmonhdr` is prepended to `gmon.out` profiling data. It records low and high program-counter bounds (`lpc`, `hpc`), total sample buffer size (`ncnt`), format version (`version`), profiling clock rate (`profrate`), and reserved `spare` fields. `GMONVERSION` defines the expected file format version.

`HISTCOUNTER` is `unsigned short`, matching the documented kernel histogram counter type. `HISTFRACTION`, `HASHFRACTION`, `ARCDENSITY`, `MINARCS`, and `MAXARCS` control sizing of histogram counters, caller hash buckets, and call-arc storage.

`struct tostruct` stores a profiled destination arc with `selfpc`, call `count`, a `link` to the next entry, and padding.

`struct rawarc` stores raw arc output with `raw_frompc`, `raw_selfpc`, and `raw_count`.

`ROUNDDOWN(x,y)` and `ROUNDUP(x,y)` provide integer rounding macros for profiling buffer sizing.

`struct gmonparam` is the in-memory profiling control block. It contains a volatile `LONG state`, histogram pointer and size (`kcount`, `kcountsize`), caller bucket pointer and size (`froms`, `fromssize`), callee arc table pointer and size (`tos`, `tossize`), `tolimit`, low/high PC bounds, text size, and hash fraction. `_gmonparam` is declared as the global instance.

Profiling states are `GMON_PROF_ON`, `GMON_PROF_BUSY`, `GMON_PROF_ERROR`, and `GMON_PROF_OFF`. Sysctl-style selectors are `GPROF_STATE`, `GPROF_COUNT`, `GPROF_FROMS`, `GPROF_TOS`, and `GPROF_GMONPARAM`.

## Control Flow

Profiling instrumentation calls `mcount()` from compiled code when profiling is enabled. The profiling runtime uses `_gmonparam` to track whether profiling is on, busy, errored, or off, and to find the buffers that accumulate histogram ticks and call arcs.

Sample collection increments `kcount` histogram counters for program-counter ranges between `lowpc` and `highpc`. Call-graph profiling hashes call sites through `froms` and stores destination/count chains in `tos`. When profiling output is written, `gmonhdr` describes the range and sample rate, while `rawarc` records call graph entries.

The sizing macros guide allocation: text size is divided by `HISTFRACTION` for histogram counters and by `HASHFRACTION` for caller buckets, with arc count bounded by `MINARCS` and `MAXARCS`.

## Dependencies

The header optionally includes `<_bsd_types.h>` for `__MINGW32__` and `<winsup.h>` for `__CYGWIN__`. It depends on types such as `size_t`, `u_int16_t`, and `LONG`, supplied by the surrounding platform headers.

The comments note that the old `profile.h` include is intentionally avoided because `profile.h` can collide with Kerberos headers on POSIX systems and may not continue to be provided by Mingw-w64.

## Integration Points

The primary integration point is compiler-inserted profiling instrumentation through `mcount()`. Runtime startup, profiling control, signal/timer sampling, and output writing all coordinate through `_gmonparam` and the structures defined here.

The `gmon.out` file format integration depends on `struct gmonhdr`, `GMONVERSION`, histogram counters, and raw arc layout. Tools such as `gprof` expect compatible layout and counter semantics.

The `GPROF_*` constants provide a sysctl-like indexing interface for code that extracts profiling state and buffers.

## Risks

Layout compatibility is the largest risk. Changing field types, order, sizes, or constants can make generated `gmon.out` files unreadable or misinterpreted by profiling tools.

Counter overflow is possible because histogram counters and arc links use 16-bit values. `MAXARCS` is derived from `HISTCOUNTER` width, so callers must respect the limit.

The global `_gmonparam` contains mutable pointers and a volatile `LONG state`. Profiling updates can be reentrant through instrumentation, so consumers must honor the busy/error/off state protocol to avoid corrupting profiling data.

The rounding macros evaluate their arguments multiple times. They should not be called with expressions that have side effects.

Conditional include differences between MinGW and Cygwin can expose missing type declarations if this header is included in a new context without the expected platform headers.

## Test and Build Signals

Build signals include successful compilation in both Cygwin and MinGW-guarded contexts, especially with profiling-enabled objects that reference `mcount()` and `_gmonparam`.

Runtime signals include producing a valid `gmon.out`, reading it with `gprof`, observing nonzero histogram samples and call arcs for profiled code, and verifying clean transitions among `GMON_PROF_ON`, `GMON_PROF_BUSY`, `GMON_PROF_ERROR`, and `GMON_PROF_OFF`. Stress tests should include many call sites to exercise `MINARCS`, `MAXARCS`, hash bucket chaining, and counter saturation behavior.
