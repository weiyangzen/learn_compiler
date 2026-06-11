# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_type_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_type_vocab.json`
- Purpose: valid 3D IR2Vec vocabulary where only type embeddings are meaningful.
- Key symbols/config: zero-filled `Opcodes`, typed vectors in `Types`, minimal `Arguments`.
- Dependencies/integration: isolates type-feature handling in IR2Vec tests.
- Risks/study notes: smaller `Arguments` set than other fixtures suggests loader must tolerate category subsets if schema rules permit.
