# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/CMakeLists.txt`
Purpose: top-level build for the `llvm-ir2vec` tool, its helper libraries, and optional Python bindings. It declares both IR and MIR LLVM link components, builds `lib/`, links `LLVMIREmbUtils` and `LLVMMIREmbUtils`, and gates bindings behind `LLVM_IR2VEC_ENABLE_PYTHON_BINDINGS`. Integration role: this is the composition point that turns shared libraries into the CLI tool; study note is that Python-binding test enablement is surfaced via cached `LLVM_IR2VEC_TEST_PYTHON_BINDINGS`.
