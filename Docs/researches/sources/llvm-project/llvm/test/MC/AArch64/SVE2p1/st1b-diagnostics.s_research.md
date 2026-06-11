# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1b-diagnostics.s`
Purpose: negative coverage for multi-vector byte stores `st1b`. Symbols/config: rejects malformed 2-/4-vector lists, invalid predicate-as-counter range `pn8..pn15`, and bad `mul vl` immediate multiples/ranges. Deps/integration: MC parser regression for list-store addressing forms. Risks/study: same structural rules recur across `st1h/w/d` and non-temporal variants.
