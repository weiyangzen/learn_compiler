# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqcvtn-diagnostics.s`
Purpose: negative validation for unsigned saturating narrow convert `uqcvtn`. Symbols/config: source must be a 2-vector `.s` tuple aligned to an even register, destination must be `.h`. Deps/integration: tuple parsing and width-rule regression for unsigned narrowing converts. Risks/study: mirrors `sqcvtn-diagnostics.s`, so behavior should remain aligned aside from mnemonic.
