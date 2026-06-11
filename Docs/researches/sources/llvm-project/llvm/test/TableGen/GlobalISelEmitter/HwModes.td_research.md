# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/HwModes.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/HwModes.td`
Purpose: verifies that `HwMode`-dependent `ValueTypeByHwMode`, `RegInfoByHwMode`, and pointer types generate distinct feature bitsets and duplicated load rules for 32-bit vs 64-bit modes. Integration role is ensuring mode selection is encoded as normal GlobalISel features; risks are inverted mode predicates, mixed pointer sizes, or sharing LLT objects incorrectly across modes.
