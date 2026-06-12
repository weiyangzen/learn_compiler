# Research: sources/uclibc-ng/ldso/ldso/avr32/resolve.S

## Purpose
Provides the AVR32 PLT resolver trampoline `_dl_linux_resolve`. It preserves call state, derives the relocation offset from GOT-entry addresses, calls the C resolver, and jumps to the resolved target.

## Important APIs/Data Structures
Exports `_dl_linux_resolve as a function symbol. It calls _dl_linux_resolver from elfinterp.c. Registers r8`, `r5/ip`, `r11`, `r12`, `lr`, and stack save/restore instructions form the ABI contract.

## Control Flow
The PLT arrives with `r8` holding GOT entry zero and `ip` holding the requested function GOT entry. The stub saves `r9-r12` and `lr`, moves the GOT base into `r11`, computes `got_offset` in `r12`, calls `_dl_linux_resolver`, moves the returned target into `ip`, restores registers, and branches through `ip`.

## Dependencies
Depends on AVR32 register conventions, PLT layout, and the C resolver signature accepting `(got_offset, got)`. It is assembled into the dynamic linker with the AVR32 relocation interpreter.

## Integration Points
Installed into the GOT/PLT resolver path by architecture startup/sysdep code. It is only meaningful if lazy binding is enabled in the C resolver.

## Risks
The companion C resolver currently returns zero, so using this lazy path would branch to address zero. Register preservation must stay synchronized with AVR32 calling conventions and PLT code.

## Test/Build Signals
Assembler success verifies register names and syntax. Runtime validation would require a PLT call through an unresolved symbol and confirmation that the computed offset matches the corresponding relocation.
