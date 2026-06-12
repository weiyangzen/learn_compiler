# Research: sources/newlib-cygwin/newlib/libc/machine/x86_64/setjmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/x86_64/setjmp.S` implements the x86_64 `setjmp`/`longjmp` ABI support for saving and restoring nonlocal-control-flow state.

## Important APIs and Data Structures

- Primary public symbols or entry points: `setjmp`, `longjmp`.
- Assembly or exported labels detected: `SYM (longjmp)`, `SYM (setjmp)`.
- Direct includes: `x86_64mach.h`.

## Control Flow

`setjmp` stores the ABI-required preserved registers, stack state, and return address into the caller-provided buffer and returns zero. `longjmp` restores that state, normalizes a zero status to one where the ABI requires it, and branches back through the saved return path. This x86_64 variant stores SysV callee-saved GPRs, stack pointer, and return address in `jmp_buf`, then restores them and returns via the saved address.

## Dependencies

The file depends on direct includes `x86_64mach.h`; SysV x86_64 register ABI and `x86_64mach.h` assembler macro definitions.

## Integration Points

The symbols satisfy the standard C nonlocal-jump API used by libc, compiler-generated code, and applications that include `<setjmp.h>`.

## Risks

A wrong saved-register set, stack-pointer slot, or return-value normalization will corrupt control flow after `longjmp`.

## Test and Build Signals

Source size signal: 53 lines. target build must assemble the file and nonlocal-jump tests should verify zero/nonzero returns and preserved callee-saved registers; x86_64 builds should assemble with the configured symbol prefix and pass memcpy/memset/setjmp or long-double layout consumers.
