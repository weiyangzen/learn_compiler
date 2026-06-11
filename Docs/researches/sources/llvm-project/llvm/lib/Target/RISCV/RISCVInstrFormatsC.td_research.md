# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsC.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsC.td`
- Purpose: TableGen format templates for the compressed (`C`) extension and compressed `.insn` directive forms.
- Important symbols: `RISCVCOpcode` (`OPC_C0`, `OPC_C1`, `OPC_C2`), `RVInst16`, compressed format classes (`RVInst16CR`, `CI`, `CSS`, `CIW`, `CL`, `CS`, `CA`, `CB`, `CJ`, `CU`, `CLB`, `CLH`, `CSB`, `CSH`), and matching `DirectiveInsn*` classes.
- Encoding model: each template captures the shared fixed fields and leaves immediate-bit packing to subclasses when the compressed ISA has per-instruction layouts. Size is fixed at 2 bytes via `RVInst16`.
- Dependencies: builds on `RVInstCommon` and `InstFormat*` definitions from `RISCVInstrFormats.td`, so it inherits the same TSFlags and operand-table machinery.
- Integration role: provides reusable format skeletons for compressed instruction definitions elsewhere in the backend and for assembler `.insn` parsing/emission of 16-bit encodings.
- Risks: compressed immediates are highly nonuniform; subclasses must set the remaining `Inst` bits correctly. The file itself is declarative, but any mistake in a subclass using these templates will encode the wrong bit slices.
- Study notes: the value here is understanding how LLVM factors compressed encodings. `RVInst16` plus specialized subclasses mirror the ISA manual structure and keep the base file small.
