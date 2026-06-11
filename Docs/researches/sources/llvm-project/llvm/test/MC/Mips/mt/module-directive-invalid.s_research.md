# Research: sources/llvm-project/llvm/test/MC/Mips/mt/module-directive-invalid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/module-directive-invalid.s`
- Purpose/coverage: negative test showing `.module mt` is illegal after prior code/state (`.set nomips16`), yielding `.module directive must appear before any code`.
- Notes: This is the MT-specific specialization of the generic module-ordering rule. It guards extension enabling via `.module` from being applied too late in the stream.
