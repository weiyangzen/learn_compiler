# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCondMov.td

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCondMov.td`
- Purpose: defines MIPS conditional-move instructions and selection patterns, plus pseudo-select fallbacks for targets without native conditional moves.
- Important symbols/configuration:
  - Base instruction classes:
    - `CMov_I_I_FT`, `CMov_I_F_FT`, `CMov_F_I_FT`, `CMov_F_F_FT`.
    - All encode tied destination/fallback constraints (`$F = $rd/$fd`).
  - Pattern multiclasses:
    - `MovzPats0/1/2` lower relational/equality `select` forms to `movz`.
    - `MovnPats` lowers nonzero / `setne` / raw-condition selects to `movn`.
  - Real instructions:
    - `MOVZ_*`, `MOVN_*`, `MOVT_*`, `MOVF_*` across 32/64-bit GPR and FP register variants.
    - Many guarded by `INSN_MIPS4_32_NOT_32R6_64R6` and `NotInMicroMips`.
  - Pseudos:
    - `PseudoSELECT_*`, `PseudoSELECTFP_*`, `PseudoD_SELECT_*` with `usesCustomInserter = 1` for expansion elsewhere.
- Dependencies:
  - Uses register classes (`GPR32`, `GPR64`, `FGR32`, `FGR64`, `AFGR64`) and comparison ops (`SLT`, `XOR`, etc.) defined in other MIPS TableGen sources.
  - Comments state some pseudos are expanded in `MipsISelLowering::EmitInstrWithCustomInserter`.
- Integration role: declarative lowering from LLVM `select` / FP condition patterns into either native cond-move instructions or backend pseudos for later expansion.
- Risks:
  - Coverage is ISA- and mode-sensitive; many instructions exclude R6 or microMIPS.
  - The dense pattern set mixes integer and FP conditions/data classes, so wrong register-class selection would be subtle.
- Study notes:
  - Separate “real cond-move ISA support” from “pseudo fallback”; both coexist here.
  - The `MovzPats*` / `MovnPats` multiclasses are the main pattern compression mechanism.
