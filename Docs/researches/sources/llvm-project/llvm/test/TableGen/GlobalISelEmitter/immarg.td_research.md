# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg.td`
Purpose: baseline import for `timm` intrinsic operands into a target instruction with an immediate operand. `SLEEP0` is the positive path and the commented `SLEEP1` notes a FIXME/crash history when trying to map `timm` through a custom operand class; risk is regressing that edge case without a clear diagnostic.
