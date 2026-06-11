# Research: sources/mold/src/input-files.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/input-files.cc`

- Purpose: parses ELF object/shared inputs, initializes sections and symbols, handles COMDAT/CREL/mergeable/debug/EH-frame details, resolves symbols, and emits output symtab entries.
- Important symbols/configuration:
  - `get_symbol()` interns global symbol objects in `ctx.symbol_map`; `demangle()` chooses Rust vs C++ demangling.
  - `InputFile` constructor validates ELF magic/size, handles extended section-count/string-table index encodings, and builds `elf_sections`/`shstrtab`.
  - `read_riscv_attributes()` parses `.riscv.attributes`; `decode_crel()` expands experimental `SHT_CREL` relocation tables.
  - `ObjectFile::initialize_sections()` is the main section filter/creation path: COMDAT groups, section-type validation, `.note.GNU-stack`, `.note.gnu.property`, strip/discard behavior, `.llvm_addrsig`, `.eh_frame`, `.debug_*`, `.got2`, `.ARM.exidx`, and relocation attachment.
  - `parse_ehframe()` extracts CIE/FDE records and associates FDEs back to live input sections.
  - `initialize_symbols()`, `resolve_symbols()`, `mark_live_objects()`, and `convert_common_symbols()` implement core symbol-resolution and archive-liveness policy.
  - `SharedFile` handles DSO-specific parsing: SONAME, `DT_NEEDED`, version strings, versioned symbol resolution, alignment/read-only inference, and symtab export.
- Dependencies: `mold.h`, TBB, filesystem/path utilities, ELF/DWARF/version structs from `elf.h`.
- Integration role: this is the main ingestion layer for almost every binary input format mold understands directly.
- Risks:
  - many ABI corner cases are handled manually, including extended indices, COMDAT quirks, CREL decoding, versioned symbols, and mergeable-section symbol rewrites;
  - symbol-ranking comments explicitly describe the chosen priority order as heuristic;
  - large amounts of state are rewritten in place (`symbols`, `sections`, fragment symbols, liveness flags), so pass ordering matters.
- Study notes: the file is especially important for understanding where raw ELF data becomes normalized mold IR.
