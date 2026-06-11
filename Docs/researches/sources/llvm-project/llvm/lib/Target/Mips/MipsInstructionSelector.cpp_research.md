# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstructionSelector.cpp

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstructionSelector.cpp`
- Purpose: GlobalISel instruction selector for Mips. It bridges legalized generic MIR opcodes into concrete Mips machine instructions, with TableGen-generated matching via `MipsGenGlobalISel.inc` plus a large manual fallback switch.
- Important symbols:
  - `MipsInstructionSelector` owns target context (`TM`, `STI`, `TII`, `TRI`, `RBI`) and overrides `select`.
  - Helpers `isRegInGprb` / `isRegInFprb` drive bank-sensitive selection.
  - `getRegClassForTypeOnBank` maps LLT + bank to concrete register classes (`GPR32`, `GPR64`, `FGR32`, `FGR64`, `AFGR64`).
  - `materialize32BitImm` emits `ORi`, `LUi`, `ADDiu`, or `LUi`+`ORi` sequences for 32-bit constants.
  - `selectLoadStoreOpCode`, `buildUnalignedStore`, `buildUnalignedLoad` cover scalar/FP/MSA memory ops and software unaligned handling.
- Dependencies/integration:
  - Uses GlobalISel core (`InstructionSelector`, `MachineIRBuilder`, generated match tables).
  - Relies heavily on `MipsSubtarget` feature checks such as `isFP64bit()`, `hasMSA()`, `systemSupportsUnalignedAccess()`, PIC mode, and jump-table layout.
  - Works after legalization/register bank selection and before MC lowering; many paths call `constrainSelectedInstRegOperands`.
- Integration role:
  - Handles many ABI/codegen-sensitive lowerings manually: `G_BRJT`, `G_GLOBAL_VALUE`, `G_JUMP_TABLE`, varargs `G_VASTART`, FP constants, HI/LO-based mul/div/remainder, compare lowering, and unaligned 32-bit memory accesses via `LWL/LWR` and `SWL/SWR`.
  - `selectImpl` is the generated fast path; manual cases fill gaps or encode Mips-specific multi-instruction sequences.
- Risks:
  - Assumptions are assert-heavy and mostly 32-bit centric; unsupported LLT/bank combinations reach `llvm_unreachable`.
  - Unaligned handling only supports 4-byte GPR accesses in this file; other unaligned cases fail selection.
  - `G_FCONSTANT` and `G_FPTOSI` handle only visible 32/64-bit cases; broader FP coverage depends elsewhere.
  - `G_ICMP`/`G_FCMP` are manually expanded and easy to regress because correctness depends on predicate inversion details and special Mips move semantics.
- Study notes:
  - Read this together with `MipsLegalizerInfo.cpp`: legalization narrows the space so selector code can assume very specific operand shapes.
  - The manual `G_GLOBAL_VALUE` and `G_BRJT` paths show how PIC vs non-PIC relocation sequences are encoded in MIR.
