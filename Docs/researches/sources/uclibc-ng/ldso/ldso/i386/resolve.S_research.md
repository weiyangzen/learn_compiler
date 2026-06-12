# Research: sources/uclibc-ng/ldso/ldso/i386/resolve.S

## Purpose
Implements the i386 lazy PLT resolver trampoline `_dl_linux_resolve`.

## Important APIs/Data Structures
Exports `_dl_linux_resolve and calls _dl_linux_resolver. Uses stack-passed tpnt and reloc_entry`, `pusha/popa`, `%eax`, `%ebx`, `and PIC GOT lookup of _dl_linux_resolver`.

## Control Flow
The stub preserves all general registers, copies the original PLT arguments, calls the C resolver, writes the resolved function address over the saved `tpnt` slot, removes temporary arguments, restores registers, and uses `ret $4` to jump to the resolved target while discarding the relocation argument.

## Dependencies
Depends on i386 PLT stack convention and C resolver signature.

## Integration Points
Installed in GOT slot 2 by `INIT_GOT` and used for lazy binding.

## Risks
Stack offsets are tightly coupled to `pusha` layout and PLT argument order. PIC path depends on correct GOT base computation.

## Test/Build Signals
Runtime validation is first-call lazy binding preserving registers and cleaning the stack correctly.
