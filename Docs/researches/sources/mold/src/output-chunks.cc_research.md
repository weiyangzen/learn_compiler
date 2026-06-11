# Research: sources/mold/src/output-chunks.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/output-chunks.cc`
- Purpose: implements most output-section/chunk construction logic: ELF/program headers, string/symbol tables, GOT/PLT, dynamic relocation packing, merged sections, `.eh_frame`, version sections, notes, compressed sections, and relocatable-output relocation tables.
- Important symbols/configuration: `find_chunk`, `to_phdr_flags`, `create_phdr`, `create_dynamic_section`, `encode_relr`, `encode_android`, `get_abs_rel_kind`, `OutputSection::scan_abs_relocations`, `to_output_esym`, `MergedSection::get_instance/resolve`, `EhFrameSection::construct/copy_buf`, plus many `Chunk` subclass `update_shdr`/`copy_buf` methods.
- Dependencies: depends on almost every major type from `mold.h`, on TBB parallel algorithms, and on target constants/traits (`E::R_*`, `supports_ifunc`, `is_arm32`, `needs_thunk`, etc.).
- Integration role: this is the main “materialization” layer turning resolved/link-analyzed state into ELF file structures and bytes. It bridges abstract linker decisions into concrete section contents, dynamic tags, PHDRs, symtabs, and relocation records.
- Risks: many branches are ABI- and target-sensitive, with subtle differences for ARM32, PPC64, SPARC, RISC-V, LoongArch, x86/x86-64. Layout-sensitive code repeatedly mixes logical addresses and file offsets; errors would be catastrophic. RELR/Android packed relocation encoding and `.eh_frame` reconstruction are especially compact and correctness-critical.
- Study notes: read in clusters rather than linearly: headers/PHDRs, dynamic relocations/GOT-PLT, symbol tables, merged sections, unwind data, versioning. The comments explain why each output artifact exists and what runtime consumer expects.
