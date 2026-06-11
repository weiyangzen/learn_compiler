# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/prevent_false_instantiations.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/prevent_false_instantiations.cpp`
Calls macro `DO_SOMETHING()` from two functions before executing both in `main()`. It is a fixture for avoiding spurious template or macro-instantiation coverage duplication.
