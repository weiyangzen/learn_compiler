# Research: sources/llvm-project/llvm/test/MC/X86/avx-ifma-att-64.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-ifma-att-64.s`
Purpose: 64-bit AT&T-syntax AVX-IFMA encoding regression for the same `vpmadd52huq`/`vpmadd52luq` pair. Important coverage includes extended registers (`%ymm14`, `%ymm13`, `%ymm12`), RIP-relative memory, scaled-index forms with high GPRs, and displacement boundaries for both `xmm` and `ymm` widths. Dependencies/config: `llvm-mc -triple=x86_64-unknown-unknown -mattr=+avxifma --show-encoding` plus `FileCheck`. Integration role: validates 64-bit parser/encoder handling for IFMA, especially VEX register-extension bits and RIP-relative addressing. Risks/study notes: this is a syntax/encoding matrix, not a feature interaction test; compare it with the 32-bit file to isolate which byte differences come from addressing mode versus vector width.
