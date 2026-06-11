# Research: sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_inconsistent_dims.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_inconsistent_dims.json`
- Purpose: intentionally malformed MIR2Vec vocabulary with inconsistent vector widths across categories.
- Key symbols/config: `Opcodes`, `CommonOperands`, `PhysicalRegisters`, and `VirtualRegisters` contain differing lengths.
- Dependencies/integration: negative validation fixture.
- Risks/study notes: targets dimension-consistency checks rather than missing-key checks.
