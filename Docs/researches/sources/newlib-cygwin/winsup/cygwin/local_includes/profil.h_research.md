# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/profil.h

Purpose: Declares Cygwin's `profil`/gprof profiling interface and address-to-counter conversion macros. It is intended to remain synchronized with Cygwin distribution behavior, with MinGW-specific guards only where needed.

Important APIs/data structures: `PROF_HZ` sets the profiling sampling frequency to 100 Hz. `PROFIDX(pc, base, scale)` maps a program counter to a counter index. `PROFADDR(idx, base, scale)` reverses a counter index to an address. `PROFSCALE(range, bins)` computes scale. `profinfo` holds target/profiling thread handles, quit event, counter buffer, low/high PC bounds, and scale.

Control flow: Implementations call `profile_ctl` with a `profinfo` and profiling buffer/range parameters; public `profil` drives profiling setup for callers. The macros perform arithmetic carefully to avoid overflow on platforms where `unsigned long long` exceeds `size_t`.

Dependencies: Uses `_WINHANDLE` as an opaque Windows handle, fixed-width integer types, and optionally `<_bsd_types.h>` under `__MINGW32__`.

Integration points: Profiling runtime code, gprof support, and libc-facing `profil` calls consume these declarations. The target and profiling thread handles connect POSIX profiling behavior to Windows thread/event primitives.

Risks: Address arithmetic must avoid overflow and preserve historical scale semantics. A too-high profiling frequency would increase runtime overhead; the comment caps it at no larger than 1000. Incorrect buffer bounds can corrupt counter memory.

Test/build signals: Build should resolve `size_t`, `uint16_t`, and `uint32_t`. Runtime signals include starting/stopping profiling, correct counter index mapping for low/high PC ranges, no writes outside the buffer, and stable sampling at `PROF_HZ`.
