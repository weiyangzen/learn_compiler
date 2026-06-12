# Research: sources/valgrind/include/pub_tool_libcsignal.h

## Purpose

`pub_tool_libcsignal.h` declares the small subset of signal-set and signal-mask operations needed by tools at the kernel-interface level.

## Important APIs and Data Structures

The APIs are `VG_(sigdelset)` for removing a signal from a `vki_sigset_t`, and `VG_(sigprocmask)` for changing or reading the kernel signal mask. Both use `vki_` signal types rather than libc signal structures.

## Control Flow

Tools construct or modify kernel-format signal sets, then call `VG_(sigprocmask)` with a `how` operation, optional new set, and optional old-set output. `VG_(sigdelset)` mutates a set in place.

## Dependencies

It includes `pub_tool_basics.h` and `pub_tool_vki.h`. The comments emphasize that vki kernel structures, not glibc structures, are the correct ABI at this layer.

## Integration Points

The header integrates with signal delivery, tool code that temporarily blocks or unblocks signals, and low-level interactions around syscalls or scheduler-sensitive regions.

## Risks

Mixing libc `sigset_t` with `vki_sigset_t` is unsafe because the layouts can differ. Only a subset of signal-set operations is exposed here; adding more requires moving declarations from core-only headers. Incorrect signal masks can perturb client execution.

## Test and Build Signals

Signals include signal-mask round-trip tests, platform vki structure build checks, and runtime tests around signal delivery while tools manipulate signal sets.
