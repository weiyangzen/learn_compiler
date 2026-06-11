# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertReadWriteCSR.cpp

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertReadWriteCSR.cpp`
- Purpose: machine-function pass that inserts `FRM` CSR save/write/restore around RVV floating-point instructions that require a static rounding mode.
- Important symbols: `RISCVInsertReadWriteCSR`, hidden option `-riscv-disable-frm-insert-opt`, `emitWriteRoundingModeOpt`, `emitWriteRoundingMode`, `SwapFRMImm`, `WriteFRMImm`, `WriteFRM`.
- Behavior: only runs when `RISCVSubtarget::hasVInstructions()` is true. The optimized path tracks current `FRM`, reuses it across instructions in a block, restores before unknown operations (`call`, `inline asm`, explicit `FRM` reads), and attaches implicit `FRM` uses to affected instructions. The fallback path wraps each static-rounding instruction individually.
- Dependencies: uses `RISCVII::getFRMOpNum` to locate round-mode operands from instruction descriptors, `MachineRegisterInfo` to allocate temporary GPR virtual registers, and target opcode definitions for CSR pseudos.
- Integration role: this is a post-instruction-selection repair pass bridging instruction encoding requirements and actual CSR state. It relies on instruction descriptors carrying round-mode metadata and on later passes honoring implicit `FRM` dependencies.
- Risks: optimization is local to a basic block and resets conservatively at calls/asm/reads, so cross-block reuse is intentionally absent. Any instruction that can affect or depend on `FRM` but is not recognized here could miscompile. The comment notes the start-of-block rounding mode is only approximated.
- Study notes: this pass handles floating-point RVV static rounding, not fixed-point VXRM. The division between `SwapFRMImm` and `WriteFRMImm` is key: first save-and-set, then overwrite without repeated saves until restore.
