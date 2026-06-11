# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsV.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsV.td`
- Purpose: TableGen format templates for standard RVV instructions, including vector config, arithmetic, unary, and load/store encodings.
- Important symbols: `RISCVVFormat` (`OPIVV`, `OPFVV`, `OPMVV`, etc.), memory-op enums (`RISCVMOP`, `RISCVLUMOP`, `RISCVSUMOP`), `RISCVWidth`, vector config classes (`RVInstVSetiVLi`, `RVInstVSetVLi`, `RVInstVSetVL`), arithmetic bases (`RVInstVBase`, `RVInstVV`, `RVInstVX`, `RVInstIVI`, `RVInstVUnary`, `RVInstVUnaryRd`), and vector load/store bases (`RVInstVLoadBase`, `RVInstVStoreBase` plus `VLU/VLS/VLX/VSU/VSS/VSX`).
- Configuration surface: config instructions explicitly `Defs = [VL, VTYPE]`; most vector ops `Uses = [VL, VTYPE]` and enable `VMConstraint`. Operand naming is standardized with `UseNamedOperandTable = true`.
- Dependencies: builds directly on the core opcode and instruction-format scaffolding in `RISCVInstrFormats.td`. C++ passes in this subset assume these records set `Uses` and TSFlags consistently.
- Integration role: this is the declarative encoding backbone for RVV. It is what makes `RISCVInsertVSETVLI.cpp` and related analyses meaningful: those passes reason about operands and flags defined through these templates.
- Risks: any mismatch between these templates and the TSFlags/operand-number accessors used by C++ passes can corrupt RVV state tracking. Because `VL`/`VTYPE` are implicit uses/defs here, downstream scheduling/liveness correctness depends on these declarations.
- Study notes: start with `RVInstVSet*` and `RVInstVBase`; they define the common contract for the rest of the RVV backend. The load/store templates also show how width, nf, and unit/strided/indexed modes are packed.
