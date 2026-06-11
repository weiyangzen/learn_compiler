# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h-diagnostics.s`
Purpose: negative coverage for non-temporal halfword stores `stnt1h`. Symbols/config: same structure as `st1h-diagnostics`, validating list rules, `pn` range, and `mul vl` index constraints. Deps/integration: parser regression shared with the NT store family. Risks/study: a synchronized sibling test; divergence from `st1h-diagnostics.s` would be suspicious.
