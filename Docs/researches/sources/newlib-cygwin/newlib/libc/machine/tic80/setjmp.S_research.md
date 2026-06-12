# Research: sources/newlib-cygwin/newlib/libc/machine/tic80/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/tic80/setjmp.S` implements the tic80 `setjmp`/`longjmp` ABI support for saving and restoring nonlocal-control-flow state.

## Important APIs and Data Structures

- Primary public symbols or entry points: `setjmp`, `longjmp`.
- Assembly or exported labels detected: `L1`, `SYM (_setjmp)`, `SYM (longjmp)`, `SYM (setjmp)`.
- Important macros: `CONCAT1`, `CONCAT2`, `SYM`, `__USER_LABEL_PREFIX__`.

## Control Flow

`setjmp` stores the ABI-required preserved registers, stack state, and return address into the caller-provided buffer and returns zero. `longjmp` restores that state, normalizes a zero status to one where the ABI requires it, and branches back through the saved return path. This tic80 variant uses user-label-prefix macros and exports `setjmp`, `_setjmp`, and `longjmp` labels for the TIC80 ABI.

## Dependencies

The file depends on newlib machine-port build and header inclusion conventions.

## Integration Points

The symbols satisfy the standard C nonlocal-jump API used by libc, compiler-generated code, and applications that include `<setjmp.h>`.

## Risks

A wrong saved-register set, stack-pointer slot, or return-value normalization will corrupt control flow after `longjmp`.

## Test and Build Signals

Source size signal: 50 lines. target build must assemble the file and nonlocal-jump tests should verify zero/nonzero returns and preserved callee-saved registers.
