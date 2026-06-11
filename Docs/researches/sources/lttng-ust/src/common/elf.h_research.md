# Research: sources/lttng-ust/src/common/elf.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/elf.h`
Purpose: declarations and helpers for the manual ELF parser. It defines normalized header structs, note constants, byte-swap/copy macros, native-endianness helpers, and hidden prototypes for the parser/query functions. Integration role is the parser’s ABI boundary inside the common library. Study note: the code intentionally normalizes 32-bit and 64-bit ELF data into one internal representation.
