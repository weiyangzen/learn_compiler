# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/Bindings/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/Bindings/CMakeLists.txt`
Purpose: build logic for optional Python bindings. It requires `LLVM_ENABLE_PIC`, Python 3.10+, and `nanobind`, then builds `ir2vec` from `PyIR2Vec.cpp`, enables exceptions/RTTI locally, and links `LLVMIREmbUtils`. Integration role: exposes the IR-only embedding library to Python without changing LLVM-wide exception settings; risk is environment sensitivity around `nanobind_DIR` discovery and the binding target depending on out-of-band Python packaging state.
