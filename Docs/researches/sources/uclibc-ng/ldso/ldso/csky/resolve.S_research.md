# Research: sources/uclibc-ng/ldso/ldso/csky/resolve.S

## Purpose
Provides the C-SKY lazy PLT resolver trampoline `_dl_linux_resolve`.

## Important APIs/Data Structures
Exports `_dl_linux_resolve and imports _dl_linux_resolver. Uses ABI-v1 registers r0-r7`, `r15`, `gb and ABI-v2 registers a0-a3`, `t0`, `t1`, `lr`, `sp`, `gb`.

## Control Flow
ABI v1 saves registers into the PLT-reserved stack area, loads module id from `gb`, calls the C resolver, restores registers, adjusts the stack back, and jumps to the resolved address. ABI v2 saves argument registers and `lr`, passes module and relocation offset to the resolver, restores state, and jumps through `t0`.

## Dependencies
Depends on C-SKY PLT layout comments: relocation offset supplied by the PLT and module pointer stored in the GOT. PIC and non-PIC call sequences differ.

## Integration Points
The GOT resolver slot installed by `INIT_GOT` points lazy PLT calls here.

## Risks
ABI-v1 relies on the PLT having already subtracted stack space. Non-PIC path has a comment indicating it may need modification.

## Test/Build Signals
Build should assemble both ABI paths. Runtime validation is first-call lazy binding with preserved original call arguments.
