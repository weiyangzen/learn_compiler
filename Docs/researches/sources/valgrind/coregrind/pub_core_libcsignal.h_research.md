# Research: sources/valgrind/coregrind/pub_core_libcsignal.h

## Purpose
Declares signal-related libc wrappers that operate on kernel `vki_` signal structures rather than host libc signal types.

## Important APIs/Data Structures
Exports signal set operations, kernel sigaction conversion and syscall wrappers, `kill`, `tkill`, and zero-timeout signal polling via `VG_(sigtimedwait_zero)`.

## Control Flow
Core signal handling manipulates signal masks/sets, updates kernel sigactions, sends signals, and polls pending signals through these wrappers.

## Dependencies
Includes `pub_tool_libcsignal.h`; relies on `vki_sigset_t`, `vki_sigaction_*`, and `vki_siginfo_t`.

## Integration Points
Used by `m_signals`, scheduler wakeups, syscall wrappers, and platform-specific signal frame handling.

## Risks
Kernel and libc structures differ, especially on Darwin. Incorrect conversion or mask operations can lose or misdeliver signals.

## Test/Build Signals
Signal tests should cover mask set algebra, sigaction round-trips, pending-signal polling, thread kill delivery, and platform-specific conversions.
