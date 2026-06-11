# Research: sources/llvm-project/llvm/unittests/Analysis/IR2VecTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/IR2VecTest.cpp`
Purpose: comprehensive unit coverage for IR2Vec embedding math, vocabulary indexing/loading, and symbolic vs flow-aware embedder behavior.

- Important symbols: `Embedding`, `Vocabulary`, `VocabStorage`, abstract `Embedder`, concrete creation via `Embedder::create(IR2VecKind::Symbolic|FlowAware, ...)`, helper fixture `IR2VecTestFixture`, temp-file fixture `VocabFileTest`.
- Dependencies: IR core classes, JSON/file-system support, `llvm/Support/Error`, instruction/type metadata, gmock matchers, death tests in debug builds.
- Integration role: covers vector algebra semantics, bounds/dimension assertions, deterministic instruction/basic-block/function embeddings, vocabulary slot mapping for opcodes/types/operands/predicates, dummy vocab generation, JSON file loading with weights, and storage flattening/iteration.
- Risks: many expectations are tied to dummy vocabulary constants and current opcode/type canonicalization tables; changes to `Instruction.def`, canonical type mapping, or default weights can ripple widely. Death tests also assume debug assertions remain stable.
- Study notes: this file doubles as the best visible spec for IR2Vec’s public surface: how embeddings combine, how vocab slots are laid out, and how symbolic vs flow-aware embeddings differ at instruction and function scope.
