# Research: sources/newlib-cygwin/newlib/libc/machine/visium/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/visium/setjmp.S` implements the visium `setjmp`/`longjmp` ABI support for saving and restoring nonlocal-control-flow state.

## Important APIs and Data Structures

- Primary public symbols or entry points: `setjmp`, `longjmp`.
- Assembly or exported labels detected: `longjmp`, `setjmp`.

## Control Flow

`setjmp` stores the ABI-required preserved registers, stack state, and return address into the caller-provided buffer and returns zero. `longjmp` restores that state, normalizes a zero status to one where the ABI requires it, and branches back through the saved return path. This visium variant saves/restores Visium preserved registers and returns through the saved branch register.

## Dependencies

The file depends on Visium ABI assumptions plus local machine helper headers.

## Integration Points

The symbols satisfy the standard C nonlocal-jump API used by libc, compiler-generated code, and applications that include `<setjmp.h>`.

## Risks

A wrong saved-register set, stack-pointer slot, or return-value normalization will corrupt control flow after `longjmp`.

## Test and Build Signals

Source size signal: 67 lines. target build must assemble the file and nonlocal-jump tests should verify zero/nonzero returns and preserved callee-saved registers.
