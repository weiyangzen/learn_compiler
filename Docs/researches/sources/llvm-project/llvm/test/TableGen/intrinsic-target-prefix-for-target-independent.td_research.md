# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-target-prefix-for-target-independent.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-target-prefix-for-target-independent.td`
Negative naming test ensuring target-independent intrinsics cannot masquerade as target-prefixed ones. `int_aarch64_foo` must be rejected because `llvm.aarch64.*` is reserved for AArch64 target intrinsics. It protects intrinsic namespace partitioning.
