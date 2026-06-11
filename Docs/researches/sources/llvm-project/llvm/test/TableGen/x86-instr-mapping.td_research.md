# Research: sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.td

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.td`
Purpose: lit/TableGen golden test for X86 instruction-mapping generation. Config: `llvm-tblgen -gen-x86-instr-mapping` against `X86.td`, then `diff` against the checked-in `x86-instr-mapping.inc`; comments point maintainers to `X86ManualInstrMapping.def` or `X86InstrMappingEmitter.cpp` when regeneration diverges. Dependencies/integration: validates backend-emitted opcode mapping tables used by X86 lowering/transform code. Risks/study notes: comments still say “fold tables,” which is harmless but mildly confusing documentation drift.
