# Research: sources/uclibc-ng/libc/signal/sigintr.c

## Purpose
Implements `siginterrupt`, toggling whether a signal handler restarts interrupted syscalls.

## Important APIs/Data Structures
`siginterrupt(int sig, int interrupt)` reads the current action, updates the global `_sigintr` set and `SA_RESTART`, then installs the action.

## Control Flow
When `SA_RESTART` exists, it calls `sigaction(sig, NULL, &action)`, adds or deletes `sig` in `_sigintr`, adjusts flags, and writes the action back; otherwise it returns `ENOSYS`.

## Dependencies
Depends on `<signal.h>` and conditionally `<errno.h>`/`<stddef.h>`; `_sigintr` is defined in `signal.c`.

## Integration Points
Directly affects future calls to `signal.c`, which consults `_sigintr` to decide whether handlers get `SA_RESTART`.

## Risks
Global `_sigintr` state is not separately locked; concurrent signal disposition changes can race. Builds without `SA_RESTART` intentionally lack functionality.

## Test/Build Signals
Tests should verify `SA_RESTART flag changes`, `_sigintr interaction with signal`, `and ENOSYS` fallback builds.
