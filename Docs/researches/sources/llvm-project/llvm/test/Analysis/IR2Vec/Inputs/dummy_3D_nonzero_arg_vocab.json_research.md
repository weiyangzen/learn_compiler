# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_arg_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_arg_vocab.json`
- Purpose: valid IR2Vec vocabulary where only `Arguments` embeddings are non-zero.
- Key symbols/config: 3D vectors, zero-filled `Opcodes`/`Types`, non-zero semantic labels for function/pointer/constant/variable and cmp predicates.
- Dependencies/integration: isolates contribution of argument embeddings in tests.
- Risks/study notes: good fixture for verifying aggregation logic does not depend on opcode/type signal.
