# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm-diagnostics.s`
Purpose: negative coverage for `frintm`. Important checks enforce width, restricted predicate, and newer-ISA gating of `/z`. Integration role: parser-level guard for round-toward-minus-infinity predicated forms. Risks/study notes: same structure as the other `frint*` diagnostics files.
