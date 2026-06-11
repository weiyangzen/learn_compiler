# Research: sources/llvm-project/llvm/test/MC/Disassembler/X86/addr32.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/Disassembler/X86/addr32.s`
Purpose: verifies the x86 disassembler preserves an `addr32` prefix on `callq` in x86_64 mode. Integration is prefix printing fidelity, with risk around eliding semantically relevant prefixes.
