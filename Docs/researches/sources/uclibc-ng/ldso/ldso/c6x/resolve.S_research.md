# Research: sources/uclibc-ng/ldso/ldso/c6x/resolve.S

## Purpose
Implements the C6X lazy resolver trampoline `_dl_linux_resolve`, preserving call registers, invoking the C resolver, and tail-calling the resolved function.

## Important APIs/Data Structures
Exports `_dl_linux_resolve`. Calls `_dl_linux_resolver`. Uses C6X register pairs `A*`/`B*`, stack pointer `B15`, return register `B3`, relocation offset in `B0`, and module pointer in `B1`.

## Control Flow
The stub saves a broad set of argument and scratch registers, moves the module pointer and relocation offset into C calling convention argument registers, calls `_dl_linux_resolver`, moves the result to a branch register, restores all saved registers, then branches to the resolved function address.

## Dependencies
Depends on C6X PLT stubs passing relocation offset and module pointer in the documented registers. It must match `_dl_linux_resolver(struct elf_resolve *, int)`.

## Integration Points
Installed into GOT/PLT setup by `INIT_GOT` in C6X sysdep code and used for first-call lazy binding.

## Risks
Register preservation is intentionally broad; missing a live argument register would corrupt the eventual callee invocation. Stack layout must remain aligned with C6X ABI expectations.

## Test/Build Signals
Assembler success checks syntax and register names. Runtime validation should call an unresolved PLT function with multiple register arguments and verify the callee sees them unchanged.
