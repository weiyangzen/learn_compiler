# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLASXInstrFormats.td

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLASXInstrFormats.td`
- Purpose: defines TableGen encoding formats for LASX vector instructions, mirroring the scalar format file but using LASX register naming/layouts.
- Important symbols:
  - LASX-specific format families such as `Fmt1RI13_XI`, `Fmt2R_XX`, `Fmt2R_XR`, `Fmt2R_CX`, multiple `Fmt2RI*` variants, `Fmt3R_XXX`, `Fmt3R_XXR`, `Fmt3R_XRR`, and `Fmt4R_XXXX`.
  - Naming encodes operand classes: `X` for LASX vector regs, `R` for scalar regs, `C` for condition/control-style small fields.
- Dependencies/configuration:
  - Builds on `LAInst` and `deriveInsnMnemonic` from the scalar format layer.
  - Intended for consumption by LASX instruction-definition files included from the main `LoongArchInstrInfo.td`.
- Integration role: this is the encoding substrate for 256-bit LASX instructions, separating bitfield layout concerns from higher-level LASX instruction/pattern definitions.
- Risks:
  - The number of mixed vector/scalar/immediate layouts is high; wrong class choice can encode valid-but-wrong instructions.
  - `Fmt2R_CX` uses a 3-bit destination field (`cd`) instead of 5-bit, which is an easy detail to miss when extending decoder or operand logic.
- Study notes:
  - Treat this file as the LASX analogue of `LoongArchInstrFormats.td`; understanding suffix conventions (`_XX`, `_XR`, `_RXI`, etc.) is the key to fast navigation.
  - When inspecting a LASX instruction def elsewhere, first decode its format suffix here to know the exact operand bit placement.
