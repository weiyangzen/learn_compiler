# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/IRUtils.h

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/IRUtils.h`
Purpose: public interface for the IR embedding helper. Important declarations are relation enum `RelationType`, `FuncEmbMap`, and `IR2VecTool` APIs for vocabulary setup, triplets, entity mappings, and embeddings; dependencies include LLVM IR types, `IR2Vec` analysis types, and `Common.h`. Integration role: defines the surface consumed by the CLI and Python bindings; study note is the explicit thread-safety warning around mutating `Vocab` through `setVocabulary`.
