# Research: sources/newlib-cygwin/newlib/libc/signal/Makefile.inc

## Purpose
Controls inclusion of newlib signal support sources and signal documentation.

## Important APIs/Data Structures
`HAVE_SIGNAL_DIR`, `libc_a_SOURCES`, `psignal.c`, `raise.c`, `signal.c`, `sig2str.c`, `LIBC_CHEWOUT_FILES`, and `LIBC_CHAPTERS`.

## Control Flow
When `HAVE_SIGNAL_DIR` is true the fragment adds all signal implementation files; documentation extraction entries and the signal chapter are listed unconditionally.

## Dependencies
Newlib make configuration and documentation tooling.

## Integration Points
Determines whether libc exports local signal handling, raise, psignal, and signal-name conversion implementations.

## Risks
Documentation entries can exist even when implementation objects are gated off. Targets providing their own signal layer must align `HAVE_SIGNAL_DIR` with symbol availability.

## Test/Build Signals
Build signals are object inclusion when `HAVE_SIGNAL_DIR` is enabled and successful doc generation for all signal `.def` outputs.
