# Research: sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-64-intel.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-64-intel.s`
Purpose: Intel-syntax companion to the 64-bit AVX-VNNI-INT16 AT&T test. Important coverage is identical in instruction set and addressing shape, but expressed as Intel operands such as `ymm12, ymm13, ymmword ptr [rbp + 8*r14 + 268435456]` and `[rip]`. Dependencies/configuration use Intel parsing/printer flags with the same `llvm-mc`/`FileCheck` exact-byte checks. Integration role: protects the Intel front end for these VNNI-INT16 encodings in 64-bit mode. Risks/study notes: the file is mostly about syntax equivalence; useful study points are RIP-relative Intel spelling and how high-register use propagates into VEX bytes.
