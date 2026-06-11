# Research: sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-intel.s`
- Purpose: Intel-syntax mirror of the AMX tile APX tests.
- Important details: same instruction set and encodings as AT&T file, but validates Intel memory syntax like `[r28 + 4*r29 + 291]` and operand order for `tileloadd`/`tilestored`.
- Integration/risk/study notes: confirms syntax-layer parity for AMX/APX; useful study contrast with the AT&T file because only spelling/order changes while EVEX bytes stay fixed.
