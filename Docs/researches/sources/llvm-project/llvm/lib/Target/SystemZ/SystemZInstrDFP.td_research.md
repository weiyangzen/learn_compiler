# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrDFP.td

Source group: `group-006591-55e6b15a8ca9`
Grouped report: `Docs/researches/groups/group-006591-55e6b15a8ca9_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrDFP.td`
Purpose: defines SystemZ decimal floating-point instruction encodings in TableGen. The file explicitly says these are currently for assembler/disassembler support, not active code generation, unless LLVM later gains `_Decimal*` type support.

Important symbols/configuration: instructions are grouped by move, conversion, unary arithmetic, binary arithmetic, and comparisons. Feature gates include `FeatureFPExtension`, `FeatureDFPZonedConversion`, and `FeatureDFPPackedConversion`. The file models architectural side effects with `Uses = [FPC]`, `Defs = [CC]`, and for `PFPO`, explicit fixed-register defs/uses (`R1L`, `F0Q`, `R0L`, `F4Q`). Representative definitions include `LTDTR`/`LTXTR`, integer/packed/zoned conversions (`CDGTR`, `CLGDTR`, `CDZT`, `CPDT`), arithmetic (`ADTR`, `MDTR`, `QADTR`), and comparisons/tests (`CDTR`, `KDTR`, `TDCXT`, `TDGXT`).

Dependencies: relies on many backend TableGen multiclasses/helpers such as `UnaryRRE`, `BinaryRRFd`, `TernaryRRFe`, `BinaryRSL`, `StoreBinaryRSL`, `BinaryRXF`, `CompareRRE`, and `TestRXE`, plus register classes like `FP64`, `FP128`, `GR32`, `GR64`, `GR128`.

Integration role: this is primarily declarative ISA coverage for SystemZ decimal FP in MC layer generation. It ensures the assembler/disassembler and opcode tables know about DFP instructions even though normal LLVM IR lowering does not target them here.

Risks: because codegen does not currently exercise these definitions, drift between architectural descriptions and real lowering support is possible. Availability is fragmented by feature predicates, so subtarget feature mismatches would change instruction surface area. CC/FPC annotations are semantically important for correctness and must stay aligned with the architecture.

Study notes: treat this as ISA inventory rather than active lowering logic. It is useful to compare the DFP instruction taxonomy and feature gating against the binary FP file to see which modeling patterns are shared and which are DFP-specific.
