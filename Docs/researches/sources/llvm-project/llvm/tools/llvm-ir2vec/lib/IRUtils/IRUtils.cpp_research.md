# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/IRUtils.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/IRUtils.cpp`
Purpose: implementation of IR triplet generation, entity mapping, vocabulary loading, and embedding extraction. Key symbols are `loadVocabulary`, `IR2VecTool::setVocabulary`, triplet generators, `createIR2VecEmbedder`, and the map/streaming methods; it depends heavily on `llvm/Analysis/IR2Vec.h` APIs like `Vocabulary` and `Embedder`. Integration role: this is the IR-mode execution core used by the CLI and Python wrapper; risks are that `writeEmbeddingsToStream` logs and returns on per-function embedder failures instead of propagating errors, `MAM` exists but is unused, and triplet generation encodes relations via vocabulary indexes whose stability depends on the external vocabulary contract.
