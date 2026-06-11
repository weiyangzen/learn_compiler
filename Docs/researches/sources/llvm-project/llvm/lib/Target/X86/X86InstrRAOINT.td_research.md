# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrRAOINT.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrRAOINT.td`
- Purpose: defines Intel RAO-INT memory arithmetic instructions.
- Important symbols/configuration:
  - Custom SelectionDAG nodes: `X86rao_add`, `X86rao_or`, `X86rao_xor`, `X86rao_and`, all chain-carrying, may-store, and memory-operating.
  - `RaoInt` multiclass emits `AADD`, `AAND`, `AOR`, `AXOR` in 32-bit and 64-bit memory-destination forms.
  - Encoding split is explicit: legacy/T8 for `NoEGPR`, EVEX/T_MAP4 for `HasEGPR` in 64-bit mode.
- Dependencies: `X86ISD::*` custom nodes, generic `BinOpMR_M` templates, predicates `HasRAOINT`/`HasEGPR`, and integer type descriptors `Xi32`/`Xi64`.
- Integration role: this is a SelectionDAG lowering surface for RAO-INT operations that mutate memory directly, not a generic arithmetic family.
- Risks:
  - Only memory forms are defined here, so consumers must already be in the custom lowering path.
  - Semantics rely on custom SDNodes plus implicit instruction-template behavior; there is little redundancy in the metadata.
- Study notes: compare with the atomic RMW families in `X86InstrMisc.td`; RAO-INT is modeled as its own DAG operation family rather than piggybacking on generic atomics.
