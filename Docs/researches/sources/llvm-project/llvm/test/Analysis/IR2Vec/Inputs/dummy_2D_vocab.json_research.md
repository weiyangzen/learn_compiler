# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_2D_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_2D_vocab.json`
- Purpose: valid IR2Vec test vocabulary with 2-dimensional embeddings for opcodes, types, and argument categories.
- Key symbols/config: top-level required sections are `Opcodes`, `Types`, and `Arguments`; includes many canonical LLVM opcode/type names and compare predicates.
- Dependencies/integration: test input for IR2Vec vocabulary loader/validator.
- Risks/study notes: useful baseline for schema and expected naming; dimensions are consistent across all vectors.
