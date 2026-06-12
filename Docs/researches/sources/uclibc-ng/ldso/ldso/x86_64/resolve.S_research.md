# Research: sources/uclibc-ng/ldso/ldso/x86_64/resolve.S

## Purpose
Implements the x86_64 PLT trampoline `_dl_linux_resolve` for lazy symbol binding. It preserves caller registers, computes the byte offset for the RELA PLT entry, calls `_dl_linux_resolver`, and tail-jumps to the resolved target.

## Important APIs/Data Structures
Exports `_dl_linux_resolve and calls _dl_linux_resolver. It relies on the PLT stack layout containing the link map and relocation index`, `converts the index to a 24-byte Elf64_Rela offset`, `and preserves %rax`, `%rcx`, `%rdx`, `%rsi`, `%rdi`, `%r8`, `and %r9`.

## Control Flow
On first PLT entry execution, the trampoline allocates stack space, saves registers, loads PLT-pushed arguments into `%rdi` and `%rsi`, multiplies the relocation index by the RELA entry size, calls the C resolver, restores registers, discards the PLT-pushed words, and jumps to the returned address.

## Dependencies
Depends on x86_64 SysV calling conventions, the PLT lazy-binding stack protocol, and `x86_64/elfinterp.c` accepting a byte relocation offset.

## Integration Points
Referenced by `INIT_GOT` in `x86_64/dl-sysdep.h`, where the GOT stores the resolver entry and module pointer for lazy binding.

## Risks
Stack alignment, register preservation, and RELA-entry scaling are high-risk. If the PLT ABI changes or the relocation index is not scaled exactly, the C resolver reads the wrong relocation record.

## Test/Build Signals
Assembler success plus runtime lazy binding on x86_64 shared libraries. Tests should include functions with register arguments to catch clobbered-register regressions.
