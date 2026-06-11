# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov-diagnostics.s`
Purpose: negative coverage for both directions of `pmov` between predicates and vector lanes. Symbols/config: validates lane restrictions by width, default-lane assumptions, and rejection of mismatched predicate widths on reverse moves. Deps/integration: targets operand parser branches for `p <- z[idx]` and `z[idx] <- p`. Risks/study: reverse-form diagnostics vary between bad lane and bad predicate type, so this file captures subtle matcher precedence.
