# Research: sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-64-att.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-64-att.s`
Purpose: 64-bit AT&T-syntax AVX-VNNI-INT16 regression. Important symbols are again the six `vpdpw*` variants, now using extended vector registers and 64-bit memory forms including RIP-relative, high-register SIB addressing, and displacement boundaries for `xmm`/`ymm`. Dependencies/configuration: `llvm-mc -triple x86_64 --show-encoding` and `FileCheck`. Integration role: verifies 64-bit encoding details, especially VEX register-extension bits and address-mode differences, for the VNNI-INT16 family. Risks/study notes: because the mnemonics differ only slightly, this file is valuable for opcode-table regression detection; compare prefix-byte deltas across the signed/unsigned families.
