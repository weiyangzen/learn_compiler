# Research: sources/mold/src/elf.h

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/elf.h`

- Purpose: central ELF ABI header for mold. It defines ELF constants, DWARF constants, target descriptors, endian-aware integer aliases, and typed layouts for ELF headers/symbols/relocations/notes/versioning records.
- Important symbols/configuration:
  - `ElfSym`, `ElfShdr`, `ElfEhdr`, `ElfPhdr`, `ElfRel`, `ElfDyn`, versioning structs, `ElfChdr`, `ElfNhdr`.
  - `ElfRel` is heavily specialized by endianness, bitness, and REL vs RELA format; SPARC64 and SH4 have bespoke layouts/semantics.
  - Machine descriptor structs (`X86_64`, `I386`, `ARM64LE`, `RV64LE`, etc.) encode per-target constants such as `e_machine`, page size, PLT sizes, trap bytes, canonical relocation kinds, and `R_FUNCALL`.
  - Concepts like `is_riscv`, `supports_ifunc`, `needs_thunk` enable target-specific template dispatch.
- Dependencies: relies on `../lib/integers.h` for packed endian-aware integer wrappers; the rest of the codebase consumes these definitions as the on-disk ABI contract.
- Integration role: foundational type layer for object parsing, relocation scanning/writing, DWARF parsing, symbol table emission, and target selection.
- Risks:
  - layout correctness depends on packed integer wrappers and host-side bitfield interpretation (`__LITTLE_ENDIAN__` branches in `ElfSym`);
  - enum lists must remain ABI-accurate across architectures;
  - special REL/RELA and SH4/SPARC64 exceptions are easy places for subtle format regressions.
- Study notes: this is the file to read first for target capabilities and relocation taxonomy.
