# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab3.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab3.json`
- Purpose: intentionally incomplete IR2Vec vocabulary missing `Arguments`.
- Key symbols/config: has `Opcodes` and `Types` only.
- Dependencies/integration: negative loader test.
- Risks/study notes: complements `incorrect_vocab2.json` by checking the other missing-section path.
