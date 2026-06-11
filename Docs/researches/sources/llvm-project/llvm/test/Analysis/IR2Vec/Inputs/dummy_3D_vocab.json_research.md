# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_vocab.json`
- Purpose: tiny synthetic IR2Vec vocabulary with lowercase names and 3D embeddings.
- Key symbols/config: only five opcodes plus one dummy type/argument category.
- Dependencies/integration: minimalist positive test input.
- Risks/study notes: naming style differs from the larger fixtures, so it is useful for testing exact parser expectations around casing and normalization.
