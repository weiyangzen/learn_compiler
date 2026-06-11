# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects/use_2.cc

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects/use_2.cc`
Undefines `DEF`, includes `header.h`, uses `f1`, `f2` on different pointer types, `f3`, and a local `foo()`. It is the contrasting object where many shared inline/template bodies are compiled without the branchy paths.
