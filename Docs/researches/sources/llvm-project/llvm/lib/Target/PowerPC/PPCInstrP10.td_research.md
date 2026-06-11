# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrP10.td

Source group: `group-006553-044e60b221ac`
Grouped report: `Docs/researches/groups/group-006553-044e60b221ac_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrP10.td`

- Purpose: foundational Power10/ISA 3.1 TableGen file. It defines new SDNodes, prefixed instruction formats, prefixed load/store families, paired-vector and MMA-support formats, Power10 scalar/vector instructions, PC-relative lowering, set-boolean lowering, and large `XXEVAL` pattern machinery.
- Important symbols/configuration:
  - SDTypes/SDNodes: `PPCxxsplti32dx`, `PPCAccBuild`, `PPCPairBuild`, `PPCAccExtractVsx`, `PPCPairExtractVsx`, `PPCxxmfacc`, `PPCsetbc`, `PPCsetbcr`, `PPClxvrzx`.
  - Core prefixed format base class `PI` carries 64-bit encoding layout and `TSFlags` like `Prefixed` and `MemriOp`.
  - Many reusable encoding classes live here: `MLS_DForm_*`, `8LS_DForm_*`, `8RR_*`, `XX3Form_AT3_XAB6`, `MMIRR_*`, `DQForm_XTp5_RA17_MEM`, `XForm_AT3`.
  - Predicate groups partition feature availability: `PrefixInstrs`, `HasP10Vector`, `PairedVectorMemops`, `PCRelativeMemops`, `IsISA3_1`, `HasVSX`, `HasFPU`.
  - Helper dags `RCCp`, `Concats`, `InsertEltShift` are shared building blocks for patterns.
- Dependencies visible here:
  - This file is the local dependency source for `PPCInstrMMA.td`: it defines the MMA-related instruction formats, accumulator SDNodes, register-copy helpers, and paired-vector composition rules that MMA patterns reuse.
  - It also depends on many pre-existing register classes, PatFrags, and base instruction classes not shown here (`I`, `XForm_*`, `VCMP`, `VAForm_1a`, etc.).
- Integration role:
  - Serves as the Power10 backend hub for encoding plus SelectionDAG lowering.
  - Prefixed loads/stores (`PL*`, `PST*`, `PLXV`, `PSTXV`, `PLXVP`, `PSTXVP`) tie generic loads/stores and PC-relative materialization nodes to ISA 3.1 instructions.
  - Set-boolean machinery (`SETBC*`, `P10ReverseSetBool`, `IntSetP10RevSetBool`, `FSetP10RevSetBool`) turns CR bits and comparisons into integer booleans efficiently.
  - `XXEVAL` support is unusually rich: reusable bitwise PatFrags plus many multiclasses encode immediate-selected ternary vector logic.
- Risks:
  - This is both an encoding library and a lowering file; mistakes in a format class can silently affect many instructions.
  - The prefixed addressing variants (`NAME`, `pc`, `nopc`, `onlypc`) are easy to misread; asm/parser-only forms and `PCRel` bit handling need tight consistency.
  - `XXEVAL` patterns are dense and immediate-driven; correctness depends on exact truth-table constants and register-class routing (`VSRC` vs `VRRC`).
  - Endianness-specific insert/extract patterns and 32/64-bit splits add another axis for subtle regressions.
- Study notes:
  - Start from the reusable encoding classes, then read the load/store families, then the pattern sections.
  - `RCCp` is the key adapter from generic vector register classes into `VSRC` for MMA/VSX instructions.
  - The file mixes assembler-facing instruction defs with codegen-only defs and asm-parser-only aliases; those flags matter when tracing behavior.
