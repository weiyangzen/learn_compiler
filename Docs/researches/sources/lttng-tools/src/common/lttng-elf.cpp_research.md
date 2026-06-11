# Research: sources/lttng-tools/src/common/lttng-elf.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lttng-elf.cpp`
- Purpose: implements low-level ELF parsing utilities used to resolve function symbols and SDT probe locations to file offsets without libelf, handling 32/64-bit and mixed endianness files.
- Important symbols: lifecycle `lttng_elf_create` / `_destroy`, validation/parsing helpers `lttng_elf_validate_and_populate`, `populate_elf_header`, `populate_section_header`, section accessors `lttng_elf_get_section_hdr_by_name`, `lttng_elf_get_section_name`, `lttng_elf_get_section_data`, address conversion `lttng_elf_convert_addr_in_text_to_offset`, and public APIs `lttng_elf_get_symbol_offset` / `lttng_elf_get_sdt_probe_offsets`.
- Dependencies/integration: depends on raw ELF structs from `<elf.h>`, endianness helpers, `lttng_read`, file-descriptor APIs, and LTTng error codes; this is a key binary-tooling component for userspace probe resolution and SDT tracepoint lookup.
- Risks/study notes: parsing is hand-rolled and pointer-heavy; several places assume section bounds and note contents are sane after limited checks; `.text` conversion rejects addresses outside the section and uses file offsets, so PIE/relocation assumptions matter; `MAX_SECTION_DATA_SIZE` caps allocation, which is an important hardening measure.
