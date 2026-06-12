# Research: sources/newlib-cygwin/libgloss/epiphany/epiphany-syscalls.h

## Purpose
Declares the Epiphany trap helper ABI used by thin POSIX-style wrappers in this libgloss port. The file is 41 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Important macros/constants: `__EPIPHANY_SIM_H_`.

## Control flow
- Epiphany wrappers are thin calls into trap helpers; the helpers bind arguments to fixed registers, execute a trap instruction, and copy the trap-reported error into `errno`.

## Dependencies
- Runtime/link dependencies: Epiphany trap helper declarations.

## Integration points
- Integrated as a shared header contract for sibling wrappers and generated stubs in the same architecture directory.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `asm_syscall`, `asm_open`, `asm_read`, `asm_write`, `asm_close`, `asm_exit`.
- Source comments identify the component as: Adapteva e-core implementation of stdio support functions ()
