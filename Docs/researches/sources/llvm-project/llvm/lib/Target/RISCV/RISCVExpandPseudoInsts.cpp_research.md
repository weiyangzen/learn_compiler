# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandPseudoInsts.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandPseudoInsts.cpp`
- Purpose: expands non-atomic RISC-V pseudos, both post-RA and pre-RA, into concrete instruction sequences.
- Important symbols: post-RA `RISCVExpandPseudo`, pre-RA `RISCVPreRAExpandPseudo`, and helpers for conditional ops, `VMSET/VMCLR`, `Zfinx/Zdinx` moves/loads/stores, `PseudoReadVLENBViaVSETVLIX0`, and address/TLS materialization.
- Dependencies: `RISCVInstrInfo`, `RISCVSubtarget`, `MachineInstrBuilder`, `LivePhysRegs`, `MCContext`, register-info subregister queries, relocation target flags like `MO_PCREL_HI`, `MO_TLS_*`, `MO_TLSDESC_*`.
- Integration role: this is a major lowering bridge from backend pseudos to real instructions. Pre-RA expansion mainly handles address materialization and TLS sequences; post-RA expansion handles conditional execution emulation and extension-specific pseudo cleanup.
- Risks: many paths mutate operands or build multi-instruction sequences that must preserve memoperands, kill flags, and live-ins. Conditional-op lowering can either branch-split CFG or map to Qualcomm conditional-move instructions if available. RV32 Zdinx load/store expansion temporarily mutates offsets for global/CPI operands and must restore them correctly.
- Study notes: good anchors are `expandCCOpToCMov` for vendor-specific predicated lowering, `expandAuipcInstPair` for generic PC-relative materialization, and the RV32 Zdinx helpers for pair-register/subregister handling.
