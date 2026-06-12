# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/crt1.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/crt1.S` provides the crt1 implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<sys/regdef.h>`.
- Publishes aliases/hidden symbols around `_start`.
- Assembly labels/entry points include `_start`, `__data_start`.

## Control Flow

Startup/control flow is link-order driven: the object contributes process-entry or constructor/destructor prologue/epilogue fragments that the linker combines with generic libc startup code.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<sys/regdef.h>`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.
- Startup fragments depend on linker ordering and can break constructors/destructors or process entry before C code runs.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
- Runtime signals include process startup, argc/argv/envp delivery, constructor/destructor execution, and clean termination for static/shared builds.
