# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.cc

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.cc`
- Purpose: implements low-level bytecode construction helpers, especially scratch-register reuse and raw opcode emission.
- Important symbols: `FindBestFitSlot`, `FindSlotByRegisters`, `GetOrCreateScratchRegisters`, `AllocateScratch`, `MarkScratchInUse`, `ReleaseScratch`, `IsScratchInUse`, `AddRawOpcode`.
- Dependencies: depends on instruction types like `AllocateIndices`, `Index<...>()`, and register handle types from the interpreter core.
- Integration role: higher-level planners can allocate scratch slabs/spans without manually managing register lifetimes, while emitting the matching `AllocateIndices` bytecode.
- Risks: scratch slot identity is matched only by slab-register index, not span; `GetOrCreateScratchRegisters` itself does not mark the slot in use, so callers must follow the protocol.
- Study notes: reuse policy is best-fit among free slots, minimizing oversizing but still preserving stable register identities.
