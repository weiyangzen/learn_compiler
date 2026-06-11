# Research: sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_invalid_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_invalid_vocab.json`
- Purpose: intentionally invalid MIR2Vec vocabulary with the wrong top-level schema.
- Key symbols/config: uses `invalid_structure` instead of expected category keys.
- Dependencies/integration: negative parser test.
- Risks/study notes: syntactically valid JSON but semantically wrong.
