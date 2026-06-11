# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic2.macho.remarks.arm64.opt.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic2.macho.remarks.arm64.opt.yaml`
Richer ARM64 remarks fixture covering multiple functions and passes: missed inline for `bar`, successful inline of `inc` into `foo`, two `gvn` `LoadClobbered` misses, stack sizes, and detailed instruction mix/counts. It models how dsymutil preserves per-function remarks; study the `Passed` vs `Missed` schema and the architecture-specific opcode inventory.
