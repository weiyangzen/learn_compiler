# Research: sources/llvm-project/llvm/test/TableGen/regunit-intervals-impossible.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/regunit-intervals-impossible.td`
Purpose: negative test for `RegistersAreIntervals = 1` when regunit renumbering cannot make all composite registers contiguous. Key symbols are `R1_R2` and conflicting `R1_R3`; dependency is `llvm/Target/Target.td` with `-gen-register-info`. Risks/study notes: captures a structural impossibility case, so allocator/generator code must reject rather than emit inconsistent interval metadata.
