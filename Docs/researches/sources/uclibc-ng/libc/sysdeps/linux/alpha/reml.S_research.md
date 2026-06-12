# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/reml.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/reml.S` provides the reml implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `"divrem.h"`.
- Defines macros/constants such as `IS_REM`, `SIZE`, `UFUNC_NAME`, `SFUNC_NAME`.

## Control Flow

The entry forwards signed division or remainder requests into the shared Alpha division/remainder macro body, which handles operand normalization, quotient/remainder construction, and the ABI return register convention.

## Dependencies

This file depends on preprocessor includes `"divrem.h"`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.
- Arithmetic helpers must preserve signed overflow, divide-by-zero, and return-register behavior expected by compiler-generated calls.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
