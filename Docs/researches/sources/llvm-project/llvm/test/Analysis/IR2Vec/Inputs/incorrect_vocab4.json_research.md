# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab4.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab4.json`
- Purpose: intentionally dimension-inconsistent IR2Vec vocabulary.
- Key symbols/config: `Types.dummyTy` has six elements while other vectors have three.
- Dependencies/integration: negative validation input.
- Risks/study notes: specifically targets vector-width consistency rather than schema presence.
