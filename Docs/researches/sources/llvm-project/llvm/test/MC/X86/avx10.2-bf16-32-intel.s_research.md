# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-32-intel.s

Source group: `group-006967-b2efd054e8c1`
Grouped report: `Docs/researches/groups/group-006967-b2efd054e8c1_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-32-intel.s`

Assembler regression test for LLVM MC’s 32-bit Intel-syntax handling of AVX10.2 BF16 instructions. The `RUN:` line drives `llvm-mc` with `-triple i386`, `-x86-asm-syntax=intel`, and `--show-encoding`, then pipes output to `FileCheck`; every block pairs a source instruction with the exact disassembly text and EVEX byte encoding expected from the assembler.

Important coverage is broad rather than algorithmic. It exercises scalar/vector BF16 opcodes such as `vaddbf16`, `vsubbf16`, `vmulbf16`, `vdivbf16`, `vmaxbf16`, `vminbf16`, fused forms like `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, compare/classification ops like `vcmpbf16`, `vfpclassbf16`, and transcendental/helper ops like `vgetexpbf16`, `vgetmantbf16`, `vreducebf16`, `vrndscalebf16`, `vrcpbf16`, `vrsqrtbf16`, `vsqrtbf16`, `vscalefbf16`, plus `vcomisbf16`. For each family it checks XMM/YMM/ZMM forms, mask registers (`{k7}`), zero-masking (`{z}`), register/register and register/memory operands, broadcast forms (`word ptr [...] {1to8|16|32}`), immediate operands where applicable, and edge-ish 32-bit addressing patterns with SIB, positive/negative displacements, and large offsets.

Dependencies are the LLVM MC assembler/disassembler text printer and the `FileCheck` test harness. The test’s real integration role is to lock down the X86 backend’s instruction definitions, EVEX encoding selection, Intel parser behavior, and pretty-printer output for AVX10.2 BF16 on 32-bit targets. Because it is purely textual, it does not validate execution semantics, CPU feature gating at runtime, or interactions outside MC encoding/printing.

Main risks are maintenance and gap risks. This file is very repetitive, so opcode-table changes can require many synchronized edits and accidental copy/paste mistakes are easy. It also only covers positive cases visible here; missing invalid-form tests, feature rejection tests, or AT&T-syntax counterparts would leave parser/diagnostic holes elsewhere. Study it as a generated-pattern-style matrix: opcode family × vector width × mask mode × operand kind × broadcast/immediate/addressing variant. That pattern is the key to understanding how LLVM’s X86 MC tests enforce ABI-relevant encoding stability.
