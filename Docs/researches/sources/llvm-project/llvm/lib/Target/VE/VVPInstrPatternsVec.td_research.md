# Research: sources/llvm-project/llvm/lib/Target/VE/VVPInstrPatternsVec.td

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VVPInstrPatternsVec.td`
- Purpose: maps `VVP_*` SDNodes onto concrete VE vector instructions and idioms.
- Important symbols/configuration: multiclasses cover vector loads/stores/gather/scatter, binary/ternary ops, merge/select, setcc, and integer reductions; patterns use true-mask folding, passthru via `_v` forms, broadcast matching via `any_broadcast`, and explicit gather-address synthesis for masked loads using `VADDUL` + `VMULUL` + `VSEQ`.
- Dependencies/integration: bridges `VVPInstrInfo.td` nodes to instruction defs from `VEInstrVec.td`.
- Risks/study notes: masked load lowering is not a direct masked-load opcode for all cases; it may synthesize gather-based forms. Also, separate short/long and packed/unpacked multiclasses make lane-width semantics easy to misread.
