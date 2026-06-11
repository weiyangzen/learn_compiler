# Research: sources/llvm-project/llvm/utils/TableGen/X86InstrMappingEmitter.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86InstrMappingEmitter.cpp`
Purpose: emits X86 opcode remapping tables for EVEX compression, NF transforms, ND-to-non-ND conversion, and SSE-to-AVX mapping. Important symbols: `X86InstrMappingEmitter`, `emitCompressEVEXTable`, `emitNFTransformTable`, `emitND2NonNDTable`, `emitSSE2AVXTable`, `printClassDef`, `printTable`, and matcher `IsMatch`; deps are `CodeGenInstruction`, `CodeGenTarget`, `X86RecognizableInstr`, TableGen error/reporting, and `X86ManualInstrMapping.def`. Integration/risk/study notes: it combines automatic structural matching with manual exclusions/overrides and also emits `checkPredicate` for compressed instructions gated by specific subtarget predicates; main risks are name-suffix conventions and encoding heuristics drifting from instruction definitions, which would silently reduce mapping coverage or choose the wrong replacement.
