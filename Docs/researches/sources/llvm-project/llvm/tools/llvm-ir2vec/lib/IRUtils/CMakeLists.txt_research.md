# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/IRUtils/CMakeLists.txt`
Purpose: build the static IR embedding utility library. It compiles `IRUtils.cpp`, depends on `intrinsics_gen`, and links `Analysis`, `Core`, and `Support`. Integration role: reusable backend for both CLI and Python bindings; no unusual configuration beyond `BUILDTREE_ONLY`.
