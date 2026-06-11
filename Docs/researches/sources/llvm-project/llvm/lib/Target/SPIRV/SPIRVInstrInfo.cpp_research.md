# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.cpp

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.cpp`
- Purpose: target instruction-info implementation for opcode classification, branch handling, fast-math/nuw/nsw capability queries, and unusual copy semantics.
- Important symbols:
  - `isConstantInstr`, `isSpecConstantInstr`, `isInlineAsmDefInstr`, `isTypeDeclInstr`, `isDecorationInstr`, `isAliasingInstr`, `isHeaderInstr`: classify SPIR-V machine instructions by module layout role.
  - `canUseFastMathFlags`: permits flags only on selected FP ops; some compare/ext-inst ops require `KHRFloatControls2`.
  - `canUseNSW`, `canUseNUW`: enumerate integer ops allowed to carry LLVM overflow flags.
  - `analyzeBranch`: deliberately returns `true` always to block generic CFG restructuring due to SPIR-V structured control-flow constraints.
  - `removeBranch` and `insertBranch`: minimal unconditional-branch support for tail merging/basic manipulation.
  - `copyPhysReg`: instead of materializing a physical copy, replaces all uses of destination with source in MRI to avoid later undef issues.
- Dependencies: generated `SPIRVGenInstrInfo.inc`, `SPIRVSubtarget`, `MachineIRBuilder`, `MachineBasicBlock`, LLVM MRI APIs.
- Integration role: informs generic codegen passes which SPIR-V instructions belong in header sections, which flags are legal, and how limited CFG edits/copies should behave for this virtual-ID target.
- Risks:
  - `copyPhysReg` is a semantic workaround; broad `replaceRegWith` may have surprising effects if used in unexpected contexts.
  - Branch analysis intentionally disables optimization opportunities to preserve structured control flow.
  - Opcode classification tables must stay synchronized with the ever-growing `.td` instruction set.
- Study notes: `isHeaderInstr` is important for emission ordering; `copyPhysReg` is a notable target-specific hack worth remembering.
