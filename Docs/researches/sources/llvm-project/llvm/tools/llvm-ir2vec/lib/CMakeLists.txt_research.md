# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/CMakeLists.txt`
Purpose: build aggregator for IR and MIR utility libraries. It simply adds `IRUtils` and `MIRUtils`. Integration role: keeps the CLI and bindings linked against separate embedding backends; no major risk beyond build-graph simplicity.
