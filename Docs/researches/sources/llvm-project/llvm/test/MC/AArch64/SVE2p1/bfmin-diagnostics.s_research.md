# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmin-diagnostics.s`
Negative test for `bfmin`, again covering restricted merge predicates, rejecting `/z`, and invalid `.s` widths.

Integration role: parser and diagnostic stability for BF16 min. Risk/study note: wording is intentionally verified, so parser refactors must preserve user-facing diagnostics.
