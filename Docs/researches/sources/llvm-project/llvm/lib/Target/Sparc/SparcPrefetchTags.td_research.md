# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcPrefetchTags.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcPrefetchTags.td`
Purpose: table-driven definition of symbolic SPARCv9 prefetch tag operands.

Important symbols/configuration: `PrefetchTag` has `Name` and `Encoding`; `PrefetchTagsList` is a `GenericTable` keyed by encoding; `lookupPrefetchTagByName` provides reverse lookup by string. Entries include `n_reads`, `one_read`, `page`, `unified`, and strong variants.

Dependencies/integration: feeds generated lookup code used by asm parsing/printing of `PrefetchTag` operands declared in `SparcInstrInfo.td`. This is ABI/encoding-facing because the numeric tag values become instruction immediates.

Risks: table content must match assembler/parser semantics exactly; duplicate or wrong encodings would affect both textual assembly and disassembly interpretation.

Study notes: this is data, not behavior. The interesting part is the generated dual lookup path by name and encoding.
