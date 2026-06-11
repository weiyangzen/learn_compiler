# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrGISel.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrGISel.td`
- Purpose: declares RISC-V-specific GlobalISel generic pseudos and maps them to target-specific `GINodeEquiv` DAG nodes.
- Important symbols: `RISCVGenericInstruction`, pseudos such as `G_SRAW`, `G_SRLW`, `G_SLLW`, `G_DIVW`, `G_DIVUW`, `G_REMUW`, `G_RORW`, `G_ROLW`, `G_CLZW`, `G_CTZW`, `G_FCVT_W_RV64`, `G_FCVT_WU_RV64`, `G_FCLASS`, `G_READ_VLENB`, `G_VMCLR_VL`, `G_VMSET_VL`, `G_SPLAT_VECTOR_SPLIT_I64_VL`, `G_VSLIDEDOWN_VL`, `G_VMV_V_V_VL`, `G_VSLIDEUP_VL`, `G_CLSW`.
- Dependencies: uses GlobalISel’s `GenericInstruction`/`GINodeEquiv` infrastructure and references RISC-V target node names such as `riscv_sraw`, `riscv_read_vlenb`, and RVV-specific pseudo nodes.
- Integration role: bridges GlobalISel IR-like generic instructions and the RISC-V backend’s target-specific selection layer. It lets legalizer/selector code name operations that do not have direct generic opcodes or need RISC-V-specific semantics.
- Risks: these are pseudo-level contracts; operand typing must match the corresponding selector/legalizer expectations exactly. Several instructions carry explicit immediate rounding-mode or policy operands, so mismatches would show up late during selection.
- Study notes: this file is intentionally small and organizational. The main thing to track is which operations require RISC-V-specific pseudos in GISel rather than reusing generic opcodes.
