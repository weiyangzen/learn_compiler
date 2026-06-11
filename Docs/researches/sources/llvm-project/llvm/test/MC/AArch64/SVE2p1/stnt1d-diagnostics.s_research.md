# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d-diagnostics.s`
Purpose: negative coverage for non-temporal doubleword stores `stnt1d`. Symbols/config: validates vector-list alignment, `pn8..pn15`, `lsl #3`-style addressing expectations, and immediate multiple/range checks. Deps/integration: MC operand validator regression for widest NT store form. Risks/study: tightly parallels `st1d-diagnostics.s`.
