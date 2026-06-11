# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.h`
- Purpose: declares the reusable bytecode builder API for register allocation, scratch management, and opcode appending.
- Important symbols: `AllocateRegister<T>()`, `ScratchRegisters`, `GetOrCreateScratchRegisters`, `AllocateScratch`, `AddOpcode<T>()`, `AddRawOpcode`, and accessors for `bytecode()` and `register_count()`.
- Dependencies: uses `Bytecode`, register handles, `Slab<uint32_t>`, and `Span<uint32_t>`.
- Integration role: forms the assembly-like layer beneath query/tree planners; it does not know dataframe semantics, only register and opcode mechanics.
- Risks: scratch lifetime is manual; forgetting `ReleaseScratch` can pessimize reuse. `AddOpcode<T>()` is unchecked static downcast over `Bytecode`, so option/type mismatches would be catastrophic.
- Study notes: comments explicitly position this as a low-level primitive intended for domain-specific builders above it.
