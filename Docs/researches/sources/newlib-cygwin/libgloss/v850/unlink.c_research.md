# Research: sources/newlib-cygwin/libgloss/v850/unlink.c

## Purpose

`unlink.c` is a V850 filesystem stub for `_unlink` where the simulator library does not provide hard-link/remove support.

## Important APIs/Data Structures

- Entry point: `_unlink()`.
- Always returns `-1`.
- Does not set `errno` or call the trap monitor.

## Control Flow

The function immediately reports failure. It accepts no typed arguments in this source, relying on the ABI only for symbol satisfaction.

## Dependencies

It includes the common V850 headers but has no active dependencies beyond linking.

## Integration Points

It prevents unresolved low-level newlib references in programs that accidentally call link/unlink-like APIs.

## Risks

Because no errno is set, callers may see stale errno values. The unprototyped signature is intentionally minimal but weak for diagnostics.

## Test/Build Signals

Build signal is successful symbol resolution in `libsim.a`; runtime signal is a `-1` return for the operation.
