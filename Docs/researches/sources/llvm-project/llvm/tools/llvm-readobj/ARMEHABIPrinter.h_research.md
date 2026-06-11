# Research: sources/llvm-project/llvm/tools/llvm-readobj/ARMEHABIPrinter.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMEHABIPrinter.h`
- Header-only implementation for printing ARM EHABI unwind data in `llvm-readobj`.
- `OpcodeDecoder` is a table-driven decoder over compact EHABI bytecode. `ring()` maps masked opcode patterns to decode routines that print textual unwind actions such as stack adjustment, register pops, and finish/spare/reserved markers.
- `PrinterContext<ET>` is the ELF-format-specific driver. It locates `.ARM.exidx` sections, decodes index entries, resolves functions/symbols, follows relocations for relocatable objects, and prints either inline compact-model opcodes or out-of-line exception tables.
- Important helpers: `PREL31()` for sign-extending place-relative offsets, `FunctionAtAddress()`, `FindExceptionTable()`, `findSectionContainingAddress()`, and `PrintExceptionTable()` for compact vs generic model handling.
- Integration role: used by `llvm-readobj` to inspect ABI-level unwind metadata for ARM ELF objects; depends on `ELFFile`, `ScopedPrinter`, and `llvm/Support/ARMEHABI.h` constants.
- Risks/study notes: much logic assumes specific relocation/layout conventions, especially for relocatable objects. Several failure paths consume/report errors minimally. `Opcodes[OI ^ 3]` reveals endian/word-order-sensitive decoding that is easy to misread without the EHABI byte layout in mind.
