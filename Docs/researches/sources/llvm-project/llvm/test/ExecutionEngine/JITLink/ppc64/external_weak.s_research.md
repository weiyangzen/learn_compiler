# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/external_weak.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/external_weak.s`
Purpose: debug-only test for PPC64 weak-symbol resolution across two linked objects. It assembles the two input fixtures and checks that the call from `external_weak_main.o` to `foo` is modeled as an external TOC-restoring branch to the chosen definition. Risk: validates graph construction and symbol-resolution semantics more than codegen.
