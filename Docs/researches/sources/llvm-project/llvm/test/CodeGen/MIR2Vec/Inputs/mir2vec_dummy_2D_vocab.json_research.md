# Research: sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_dummy_2D_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_dummy_2D_vocab.json`
- Purpose: valid MIR2Vec vocabulary fixture with 2D embeddings.
- Key symbols/config: required sections are `Opcodes`, `CommonOperands`, `PhysicalRegisters`, and `VirtualRegisters`; uses x86-like opcode/register classes.
- Dependencies/integration: test input for MIR2Vec vocabulary parser/consumer.
- Risks/study notes: consistent vector dimensions make it a positive baseline.
