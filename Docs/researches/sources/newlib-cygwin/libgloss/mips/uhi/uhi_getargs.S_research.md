# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_getargs.S

## Purpose
Builds `argc`, `argv`, and a null `envp` on the initial stack by querying UHI argument services.

## Important APIs/Data Structures
Exports `__getargs`. Uses UHI operations `__MIPS_UHI_ARGC`, `__MIPS_UHI_ARGLEN`, and `__MIPS_UHI_ARGN`. Uses ABI macros from `asm.h` and register names from `regdef.h`.

## Control Flow
The routine queries argument count, allocates an argv array on the stack, loops over each argument to query its length, allocates aligned string storage, fetches the argument string into that storage, and finally returns `argc` in `a0`, `argv` in `a1`, and a null `envp` pointer area in `a2`.

## Dependencies
Includes `<mips/asm.h>`, `<mips/regdef.h>`, `<mips/cpu.h>`, and `<mips/uhi_syscalls.h>`. Depends on stack alignment macros, pointer-size macros, and UHI argument support.

## Integration Points
Called by startup code before invoking `main`, allowing hosted command-line arguments in a bare-metal UHI environment.

## Risks
Errors return early with partial stack allocation. Large argument lists or strings consume startup stack. Correctness depends on ABI-specific pointer and alignment macros.

## Test/Build Signals
Run under UHI with zero, one, and multiple arguments, including long strings, and verify `main(argc, argv, envp)` receives expected values.
