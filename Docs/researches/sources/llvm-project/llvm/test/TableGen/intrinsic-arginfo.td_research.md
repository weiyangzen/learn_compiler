# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-arginfo.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-arginfo.td`
Intrinsic backend test for pretty-print metadata. `ArgInfo`, `ArgName`, and `ImmArgPrinter` attached to `int_dummy_foo_bar` and `int_my_fadd_f32` must generate dispatch code in `printImmArg`. This is part of LLVM intrinsic diagnostics/user-facing formatting.
