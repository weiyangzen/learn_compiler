# Research: sources/uclibc-ng/ldso/ldso/cris/resolve.S

## Purpose
Provides the CRIS lazy PLT resolver trampoline `_dl_linux_resolve`.

## Important APIs/Data Structures
Exports `_dl_linux_resolve and calls _dl_linux_resolver. Uses CRIS registers including $r10`, `$r11`, `$mof`, `$srp`, `$acr`, and variant-specific v32/non-v32 instruction sequences.

## Control Flow
The PLT enters with relocation offset on the stack and module pointer in `MOF`. The stub saves registers, prepares resolver arguments, calls the C resolver through PIC or non-PIC addressing, places the resolved address where the final jump will use it, restores registers, and transfers control to the resolved function.

## Dependencies
Depends on CRIS PLT stack/register convention and matching C resolver signature.

## Integration Points
The resolver address is installed by CRIS GOT initialization in `dl-sysdep.h`.

## Risks
Separate v32 and non-v32 paths must preserve the same logical ABI. Stack offset mistakes would pass the wrong relocation entry or corrupt the caller.

## Test/Build Signals
Assembler coverage should include both `__arch_v32` and non-v32 variants. Runtime validation is first-call lazy binding with preserved argument registers.
