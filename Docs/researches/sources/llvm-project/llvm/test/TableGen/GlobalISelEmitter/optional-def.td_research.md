# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/optional-def.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/optional-def.td`
Purpose: tests `OptionalDefOperand` handling in GlobalISel, both valid expansion and rejection cases. Key symbols are `cc_out`, `s_cc_out`, `tst1`, `tst2`, and invalid optional defs `not_leaf`, `not_rec`, `not_reg`; dependencies are target/common TableGen support and stderr warning checks. Integration role: verifies optional defs become fixed dead defining registers like `B0`, `F0`, or `NoRegister`, and that malformed optional-def defaults are skipped with specific diagnostics. Risk/study note: comments already note deeper cases crash elsewhere, so this file documents current boundary conditions.
