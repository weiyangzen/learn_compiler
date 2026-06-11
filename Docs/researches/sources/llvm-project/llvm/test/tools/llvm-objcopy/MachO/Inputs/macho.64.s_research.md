# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.64.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.64.s`
- Purpose: 64-bit analogue of `macho.32.s`, with `_main`, `__Z1fi`, and `_x` in `__DATA,__data`. It uses RIP-relative addressing (`_x(%rip)`) and normal 64-bit prologue/epilogue patterns.
- Dependencies/integration/risk/study notes: Key symbols are unchanged, but the ABI surface differs: 64-bit registers, 16-byte stack frame style, and Mach-O 64 unwind/CFI emission. Useful for comparing how objcopy handles x86_64 Mach-O versus i386 fixtures.
