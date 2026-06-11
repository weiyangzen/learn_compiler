# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-templates.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-templates.cpp`
Template source where `func<T>` branches on `x`, and `main` calls three instantiations with different truthiness. It demonstrates that llvm-cov should attribute branch counts per template instantiation, not only to the template definition.
