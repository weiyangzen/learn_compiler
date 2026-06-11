# Research: sources/llvm-project/llvm/test/MC/Mips/macro-la-bad.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-la-bad.s`
- Purpose: negative/diagnostic coverage for `la` when the operand exceeds 32-bit immediate rules in O32/N32, and warning behavior in N64.
- Key config: runs O32, N32, N64 separately; expects hard errors for `0x100000000` in O32/N32 and warnings in N64.
- Important symbols: `symbol` line checks that symbolic `la` warns in N64 but not N32.
- Integration role: locks ABI-dependent diagnostics, not codegen.
- Risks/study notes: this file documents a semantic split between “load immediate/address” and “load 64-bit address” warning policy.
