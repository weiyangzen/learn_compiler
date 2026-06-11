# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frintp-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintp-diagnostics.s`
Purpose: negative parser checks for `frintp`. Important constraints: invalid `.b`, `/z` gated to `sme2p2 or sve2p2`, and restricted predicate range. Integration role: one more rounding-family validator. Risks/study notes: no unique parser rule beyond the shared family pattern.
