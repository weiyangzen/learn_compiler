# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfbf.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfbf.td`
- Purpose: TableGen definitions for experimental `Zvfbfmin`/`Zvfbfwma` BF16 vector support, covering real instructions, pseudo families, and intrinsic/SelectionDAG pattern bindings.
- Important symbols: real ops `VFWCVTBF16_F_F_V`, `VFNCVTBF16_F_F_W`, `VFWMACCBF16_V`; BF16 widening map `AllWidenableIntToBF16Vectors`; large pseudo families such as `VPseudoVALU_*_BF16`, `VPseudoVFWALU_*_BF16`, `VPseudoVNCVTD_*_BF16`, and the `_ALT` pseudo namespace under `HasVInstructionsBF16`.
- Dependencies/config: heavily relies on shared RVV multiclasses (`VPseudoBinary*`, `VPatConversion*`, `Sched*`) plus predicates like `HasStdExtZvfbfmin`, `HasStdExtZvfbfwma`, `HasStdExtZvfofp8min`, and alternative-format gating via `AltFmtType = IS_ALTFMT`; many ops declare `Uses = [FRM, VL, VTYPE]` and `mayRaiseFPException = true`.
- Integration role: this file is the BF16 wiring layer between ISA encodings, pseudo instruction space, scheduling classes, and intrinsic lowering for arithmetic, compare, conversion, scalar move, merge, and slide operations.
- Risks/study notes: duplicated pseudo names for widening add/sub (`PseudoVFWADD_ALT`, `PseudoVFWSUB_ALT`) intentionally cover both `VV/VF` and `WV/WF` forms; conversion pattern names are very similar, so study with attention to `V` vs `W` direction and whether rounding-mode variants use `VPatConversion` or `VPatConversionRoundingMode`.
