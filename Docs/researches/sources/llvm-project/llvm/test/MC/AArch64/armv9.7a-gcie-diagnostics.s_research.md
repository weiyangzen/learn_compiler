# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-gcie-diagnostics.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-gcie-diagnostics.s`
- Purpose: negative diagnostics test for `FEAT_GCIE` instruction syntax.
- Important symbols/configuration: invalid forms of `gsb`, `gicr`, and `gic`; checks specific parser errors like “invalid operand”, “expected register operand”, and register-required/register-forbidden mismatches.
- Dependencies: `not llvm-mc ... -mattr=+gcie` so feature is enabled and failures isolate syntax/operand validation rather than feature gating.
- Integration role: protects MC parser diagnostics for GCIE mnemonics and operand classes.
- Risks/study notes: does not check encoding or disassembly; only verifies front-end error strings, so wording changes are test-sensitive.
