# Research: sources/uclibc-ng/ldso/ldso/frv/resolve.S

## Purpose
Implements the FR-V lazy resolver trampoline `_dl_linux_resolve`.

## Important APIs/Data Structures
Exports hidden `_dl_linux_resolve and calls _dl_linux_resolver. Uses FR-V registers gr8-gr15`, `lr`, stack saves, and the function descriptor returned by the C resolver.

## Control Flow
The PLT enters with the lazy PLT entry in `gr14` and caller GOT in `gr15`. The stub saves argument registers and `lr`, loads module and relocation number, calls the C resolver, reads the returned function descriptor, restores registers, and jumps to the descriptor entry.

## Dependencies
Depends on FR-V FDPIC PLT convention and `struct funcdesc_value` layout.

## Integration Points
Installed as the lazy resolver through FDPIC GOT initialization.

## Risks
Register preservation and descriptor load must match the FR-V calling convention exactly. A mismatch would corrupt arguments or branch to the wrong entry.

## Test/Build Signals
Assembler success validates syntax. Runtime validation is a lazy PLT call preserving arguments and switching to the callee's GOT context.
