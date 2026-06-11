# Research: sources/llvm-project/llvm/unittests/CodeGen/MachineInstrTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/MachineInstrTest.cpp`
- Purpose: exercises `MachineInstr` identity, hashing, printing, span/iterator behavior, extra-info storage, debug operand marking, `BuildMI` metadata propagation, operand splicing, and bundle-aware erasure semantics.
- Important symbols/config: `createMCContext()` builds a minimal ELF `MCContext`; `checkHashAndIsEqualMatch()` asserts `MachineInstrExpressionTrait::isEqual` stays symmetric and consistent with `getHashValue`; `HasMIMetadata` matcher checks `DebugLoc` plus `PCSections`.
- Dependencies: heavy CodeGen/MC/IR test scaffolding plus `MFCommon.inc` for `MachineFunction` creation; uses raw `MCInstrDesc`/`MCOperandInfo` literals instead of target tables.
- Integration role: protects low-level invariants relied on by CSE-like MI hashing, debug printing, extra metadata transport, builder overloads, operand list mutation, and bundle editing in machine IR passes.
- Risks: tests rely on synthetic descriptors and sentinel register values (`0`, negative-cast virtual regs), so failures usually indicate semantic changes in generic `MachineInstr` helpers rather than target behavior; string-based print checks are brittle to formatting changes.
- Study notes: the extra-info tests are the clearest map of which side-channel fields live on `MachineInstr` (`MMOs`, pre/post symbols, heap alloc marker, `PCSections`, MMRA metadata) and how setters preserve unrelated payload.
