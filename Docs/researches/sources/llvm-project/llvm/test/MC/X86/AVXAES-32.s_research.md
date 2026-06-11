# Research: sources/llvm-project/llvm/test/MC/X86/AVXAES-32.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AVXAES-32.s`
- Purpose: MC-layer encoding regression test for 32-bit AVX AES instructions.
- Important symbols/config: `// RUN: llvm-mc -triple i386-unknown-unknown --show-encoding %s | FileCheck %s`; checks `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`, `vaesimc`, `vaeskeygenassist`.
- Dependencies: LLVM X86 MC assembler, VEX encoding support, FileCheck exact byte matching.
- Integration role: Verifies i386 encoder behavior across register, absolute-memory, base, base+index, positive/negative displacement, and immediate forms.
- Risks: Coverage is encoding-only; no decode/feature-gating assertions. `vaeskeygenassist` only uses immediate `$0`, so other imm8 values are not exercised.
- Study notes: Good reference for how 3-operand VEX AES forms map to opcodes `dc`..`df`/`db`, and how 32-bit absolute addresses are emitted.
