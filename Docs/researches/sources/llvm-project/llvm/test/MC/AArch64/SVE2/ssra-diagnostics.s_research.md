# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra-diagnostics.s`
Negative immediate parser test for `ssra`, covering width-specific `1..8/16/32/64` ranges, rejecting width mismatches, and flagging predicated `movprfx` incompatibility. It integrates with the MC immediate parser and sequencing checks for the non-rounding signed shift-right-accumulate family, with the usual risk of brittle diagnostic wording.
