# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/modules-pruning.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/modules-pruning.cpp`
Module-debug-info pruning test built with Clang modules and a synthetic `modules.modulemap`; the interesting symbol is `M::Template<T>::isRef`. It checks that dsymutil preserves the relevant nested module/class/member declaration path without emitting unrelated module clutter.
