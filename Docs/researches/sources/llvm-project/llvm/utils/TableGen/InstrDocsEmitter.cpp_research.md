# Research: sources/llvm-project/llvm/utils/TableGen/InstrDocsEmitter.cpp

Source group: `group-007282-95be1b2a56ac`
Grouped report: `Docs/researches/groups/group-007282-95be1b2a56ac_research.md`

## `sources/llvm-project/llvm/utils/TableGen/InstrDocsEmitter.cpp`
- Purpose: TableGen backend for `-gen-instr-docs`. It emits reStructuredText documentation for target machine opcodes, covering asm strings, flags, operands, constraints, implicit regs, and predicates.
- Important symbols/config: helpers `writeTitle`, `writeHeader`, `escapeForRST`; main entry `EmitInstrDocs`; backend registration `TableGen::Emitter::Opt X("gen-instr-docs", ...)`.
- Core logic: constructs `CodeGenDAGPatterns`/`CodeGenTarget`, derives parser variant count, iterates `Target.getInstructions()`, skips `TargetOpcode` namespace instructions, then prints per-instruction sections. Operand formatting handles compound `MIOperandInfo` operands by expanding suboperands and synthesizing names for anonymous ones.
- Dependencies: uses `CodeGenDAGPatterns` for target context, `CodeGenInstruction` for instruction metadata, `CodeGenTarget` for instruction and asm-variant enumeration, and plain TableGen `Record` access for constraints/predicates.
- Integration role: purely documentation-generation; no matcher/build logic. It converts target instruction metadata already modeled in TableGen into human-readable RST, likely for generated ISA/reference docs.
- Risks/constraints visible here: output is only as complete as `CodeGenInstruction` metadata; target-independent opcodes are omitted entirely; flags are hardcoded in the emitter, so newly added instruction booleans require emitter updates; escaping is minimal and focused on newline/tab/trailing-underscore-sensitive cases rather than full RST sanitization.
- Study notes: this file is straightforward. The most relevant details are the operand-printing split between single `MachineInstr` operands and compound operands, and the explicit flag list, which documents exactly which instruction properties are surfaced in generated docs.
