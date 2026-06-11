# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/Bindings/PyIR2Vec.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/Bindings/PyIR2Vec.cpp`
Purpose: nanobind-based Python wrapper over IR2Vec vocabulary loading and embedding APIs. Main symbols are `getLLVMIR`, `PyVocab`, `PyIR2VecTool`, and the `NB_MODULE(ir2vec, m)` registrations; dependencies are LLVM IR parsing plus `IRUtils/IRUtils.h` and nanobind ndarray/string/ownership utilities. Integration role: loads one module per tool instance and exposes function, basic-block, and instruction embeddings as NumPy-backed arrays; risks are repeated heap copies for every returned vector, instruction/basic-block dict keys being raw IR print strings or BB names, and no thread-safety guarantees beyond the note about immutable vocabulary usage.
