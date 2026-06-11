# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/CMakeLists.txt`
Purpose: build the static MIR embedding utility library. It compiles `MIRUtils.cpp`, depends on `intrinsics_gen`, and links `CodeGen` and `Target`. Integration role: separate MIR backend parallel to IRUtils; build is intentionally narrower than the CLI’s full MIR parser target set.
