# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsDSPInstrFormats.td

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsDSPInstrFormats.td`
- Purpose: low-level TableGen encoding-format definitions and DSP-specific predicates/mappings for MIPS DSP ASE instructions.
- Important symbols/configuration:
  - `Dsp2MicroMips`: `InstrMapping` from DSP to microMIPS DSP forms keyed by `BaseOpcode` and `Arch`.
  - Feature predicates:
    - `HasDSP`, `HasDSPR2`, `HasDSPR3`.
    - `ISA_DSPR2`, `ISA_DSPR3` convenience classes.
  - Base classes:
    - `DSPInst`, `PseudoDSP`, `DSPInstAlias`.
  - Encoding format classes:
    - `ADDU_QB_FMT`, `CMP_EQ_QB_R2_FMT/R3_FMT`, `LX_FMT`, `DPA_W_PH_FMT`, `MULT_FMT`, `MFHI_FMT`, `RDDSP_FMT`, `WRDSP_FMT`, `BPOSGE32_FMT`, `INSV_FMT`, and many others.
  - Shared field constants:
    - `SPECIAL3_OPCODE`, `REGIMM_OPCODE`.
- Dependencies:
  - Builds on broader MIPS TableGen infrastructure (`MipsInst`, `Predicate`, instruction field conventions).
- Integration role: reusable encoding layer consumed by `MipsDSPInstrInfo.td` to define concrete DSP instructions without repeating bitfield layouts.
- Risks:
  - Pure encoding layer, so mistakes here silently affect many concrete instructions at once.
  - The `InstrMapping` relationship to microMIPS matters for disassembly/assembly consistency.
- Study notes:
  - Treat this as the bitfield vocabulary file; the semantic instruction descriptions are in `MipsDSPInstrInfo.td`.
