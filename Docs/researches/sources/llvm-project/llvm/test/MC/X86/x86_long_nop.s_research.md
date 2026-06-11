# Research: sources/llvm-project/llvm/test/MC/X86/x86_long_nop.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_long_nop.s`
This file tests CPU-specific long-NOP emission for alignment on X86, across many `-mcpu` values and both 32- and 64-bit triples. The key behavior is how `.p2align 5` is filled: some CPUs use 10-byte NOPs, some 11-byte, some 15-byte, Silvermont prefers 7-byte, and Lakemont falls back to 1-byte NOPs. Integration role: target scheduling/assembler policy for alignment padding. Risk is platform-policy drift: when CPU models or preferred NOP tables change, many expectations move at once.
