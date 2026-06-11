# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-ir2vec/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-ir2vec/BUILD.gn`
Purpose: builds `llvm-ir2vec`. Key symbols: depends on local `IRUtils` and `MIRUtils` libs plus Analysis, CodeGen/MIRParser, IR/IRReader, Support, and all-target asm parser/codegen/desc/info groups; includes local `lib` dir. Integration: embedding/vectorization tool over IR and MIR. Risks/study: all-target deps suggest MIR embeddings require backend registrations.
