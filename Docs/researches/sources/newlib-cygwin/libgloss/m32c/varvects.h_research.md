# Research: sources/newlib-cygwin/libgloss/m32c/varvects.h

## Purpose
M32C variable-vector API header exposing interrupt function typedefs and `_set_var_vect` helper macro. Renesas M32C/R8C/M16C libgloss support: startup, simulator syscall shims, linker-script generation, vector hooks, and sample runtime code.

## Important APIs/Data Structures
Key macros/constants: `_VARVECTS_H_`, `_set_var_vect`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on `m32csys.h`, shared `syscall.h`, generated linker scripts, simulator-reserved RAM conventions, and M32C assembly syntax.

## Integration Points
Built by `m32c/Makefile.in` into `crt0.o`, `crtn.o`, `libsim.a`, `libm32cgloss.a`, installed headers, and generated scripts. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The M32C makefile builds `libsim.a`, `libm32cgloss.a`, CRT objects, and generated linker scripts; sample/simulator runs are the practical signal.
