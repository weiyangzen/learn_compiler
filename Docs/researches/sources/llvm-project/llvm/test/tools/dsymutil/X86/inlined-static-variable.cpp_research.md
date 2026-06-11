# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/inlined-static-variable.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/inlined-static-variable.cpp`
Classic-linker test source matching the parallel one: dead inline functions contribute live statics through inlining into `foo()`. FileCheck here expects explicit subprogram/variable nesting rather than artificial type units, which is the main mode-specific distinction.
