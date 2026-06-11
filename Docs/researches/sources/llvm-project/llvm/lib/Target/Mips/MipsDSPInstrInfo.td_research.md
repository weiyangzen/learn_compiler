# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsDSPInstrInfo.td

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsDSPInstrInfo.td`
- Purpose: full MIPS DSP ASE instruction definition file, combining SDNodes, operand predicates, encodings, semantic descriptions, pseudos, aliases, and SelectionDAG patterns for DSP rev1/rev2 instructions.
- Important symbols/configuration:
  - Immediate predicates: `immZExt*`, `immSExt*`, timed variants.
  - DSP SDNodes / type profiles:
    - extraction, shift, DPA, DSP setcc/select nodes (`MipsEXTP`, `MipsSHILO`, `MipsDPA_W_PH`, `MipsSETCC_DSP`, `MipsSELECT_CC_DSP`, etc.).
  - Descriptor base classes:
    - families for arithmetic, shifts, loads, append/prepend, extract, accumulator ops, comparisons, branches, etc.
  - Concrete instruction defs:
    - Large rev1 and rev2 inventories like `ADDU_QB`, `SHLL_PH`, `MULSAQ_S_W_PH`, `CMPU_EQ_QB`, `EXTR_W`, `RDDSP`, `WRDSP`, `APPEND`, `BALIGN`, `PREPEND`, many more.
  - Pseudos / expansions:
    - `LOAD_ACC64DSP`, `STORE_ACC64DSP`, DSP `CMP`/`PICK` pseudos, `PseudoMTLOHI_DSP`.
  - Pattern layer:
    - `DSPPat`, bitconvert/load/store patterns, binary op patterns, shift patterns, DSP `SETCC`/`SELECT_CC` lowering, extraction patterns, indexed-load patterns.
- Dependencies:
  - Consumes format classes from `MipsDSPInstrFormats.td`.
  - Depends on many target register classes, intrinsics (`int_mips_*`), and generic SelectionDAG nodes/types.
- Integration role: primary declarative source for DSP instruction semantics, codegen matching, and assembler/disassembler metadata.
- Risks:
  - Very high fan-out: a wrong pattern or descriptor affects intrinsics, generic vector-like lowering, and printed assembly simultaneously.
  - Some instructions/patterns are predicated on `HasDSP`, `HasDSPR2`, `NotInMicroMips`; variant gating is easy to miss.
  - Pseudo compare/pick layering means some behavior is intentionally indirect rather than one-step instruction selection.
- Study notes:
  - Read in layers: SDNodes -> descriptor bases -> concrete defs -> bottom-of-file patterns.
  - The file mixes semantic modeling and ISA description; keeping those concerns separate helps when tracing a single instruction family.
