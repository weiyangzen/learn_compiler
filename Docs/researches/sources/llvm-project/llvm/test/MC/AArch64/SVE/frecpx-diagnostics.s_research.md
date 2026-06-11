# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx-diagnostics.s`
Purpose: negative coverage for predicated `frecpx`. Important checks reject `.b`, reject `/z` form as requiring newer `sme2p2 or sve2p2`, and reject predicate `p8`. Integration role: validates both operand shape and architecture-version gating diagnostics. Risks/study notes: the `/m` vs `/z` distinction is semantically important and easy to miss.
