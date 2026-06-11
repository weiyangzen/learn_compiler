# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFPU.td

Source group: `group-006536-1aeb971ac8bd`
Grouped report: `Docs/researches/groups/group-006536-1aeb971ac8bd_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFPU.td`
Purpose: TableGen definition file for MIPS floating-point ISA support. It defines SelectionDAG nodes, operand types, predicates for FP register modes, reusable instruction templates, concrete FP instructions, pseudo-instructions, aliases, and isel patterns for scalar/pair-single FPU operations.

Important symbols/configuration:
- Custom DAG node types and nodes: `SDT_MipsFPCmp`, `MipsFPCmp`, `MipsFPBrcond`, `MipsTruncIntFP`, `MipsBuildPairF64`, `MipsExtractElementF64`, `MipsMTC1_D64`.
- FP mode predicates: `IsFP64bit`, `NotFP64bit`, `IsSingleFloat`, `IsNotSoftFloat`, `HasMips3D`; register-mode classes `FGR_32`, `FGR_64`, `HARDFLOAT`.
- Core instruction templates: `ADDS_FT`, `ABSS_FT`, `ROUND_M`, `MFC1_FT`, `MTC1_FT`, `LW_FT`, `SW_FT`, `MADDS_FT`, `BC1F_FT`, `CEQS_FT`, `C_COND_FT`.
- Concrete instruction families cover conversions, arithmetic, compare/branch, loads/stores, moves to/from GPRs and control regs, fused multiply-add/subtract, pair-single ops, and assembler pseudos/aliases.

Dependencies/integration:
- Built on generic MIPS base classes from `MipsInstrInfo.td`/`MipsInstrFormats.td` such as `InstSE`, `MMRel`, `StdMMR6Rel`, encoding classes like `ABSS_FM`, `ADDS_FM`, `BC1F_FM`, `MFC1_FM`, `LW_FM`.
- Consumes subtarget predicates and register operands defined elsewhere (`FGR32Opnd`, `AFGR64Opnd`, `FGR64Opnd`, `FCCRegsOpnd`, `Feature*`).
- Feeds generated opcodes and metadata used later by C++ hazard logic in `MipsInstrInfo.cpp` (`HasFPUDelaySlot` explicitly names `MTC1`, `MFC1`, `DMTC1`, `DMFC1`, `FCMP_*`).

Risks:
- Heavy predicate layering means feature interactions are easy to mis-specify, especially `FGR_32` vs `FGR_64`, `NotInMicroMips`, R5900 exclusions, and MIPS32r6/64r6 removals.
- Several comments mark architectural workarounds or known gaps: `MTC1_64_FT` “white lie” tied to `expandBuildPairF64`, `FCMP_*` hardwires `fcc = 0`, and `LUXC1` notes a FIXME for `FGR_32`.
- Many aliases collapse to `$fcc0`; correctness depends on assembler/parser rejection paths for unsupported ISA forms.

Study notes:
- The file is organized from DAG semantics to templates to concrete instructions to aliases/patterns; reading in that order helps.
- `AdditionalPredicates`, `DecoderNamespace`, `Uses = [FCR31]`, and `mayRaiseFPException` are the main behavioral knobs.
- The pattern section at the end is key for understanding how IR ops like `fpextend`, `fpround`, integer↔FP conversion, and fused-negate forms map onto MIPS FPU instructions.
