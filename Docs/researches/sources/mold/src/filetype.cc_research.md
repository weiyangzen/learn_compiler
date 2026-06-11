# Research: sources/mold/src/filetype.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/filetype.cc`

- Purpose: classifies mapped inputs as ELF object/DSO, GCC LTO object, archive, thin archive, linker script text, LLVM bitcode, empty, or unknown, and derives machine type strings.
- Important symbols/configuration:
  - `is_text_file()` is a lightweight heuristic used only after stronger magic checks.
  - `is_gcc_lto_obj<E>()` recognizes FAT LTO by `.gnu.lto_.symtab.*` and slim LTO by `__gnu_lto_*` common symbols.
  - `get_file_type()` uses ELF magic plus `EI_DATA`, `EI_CLASS`, `e_type`, archive magics, and bitcode magics.
  - `get_elf_type()` maps `e_machine` + endianness/class to mold target names.
  - `get_machine_type()` recurses into archives and linker scripts.
- Dependencies: `mold.h`, `Elf*` types/constants from `elf.h`, archive readers, and `Script`.
- Integration role: front-door dispatch for input handling and linker-script target filtering.
- Risks:
  - direct header/section casting assumes structurally valid files after only shallow checks;
  - the text-file heuristic can misclassify arbitrary printable binaries;
  - machine detection is limited to the explicit `EM_*` cases listed here.
- Study notes: GCC FAT LTO is intentionally treated as regular ELF when the active plugin is LLVMgold.
