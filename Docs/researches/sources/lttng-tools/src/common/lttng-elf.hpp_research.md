# Research: sources/lttng-tools/src/common/lttng-elf.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lttng-elf.hpp`
- Purpose: exposes the ELF-resolution APIs as exported C linkage.
- Important symbols: `lttng_elf_get_symbol_offset(int fd, char *symbol, uint64_t *offset)` and `lttng_elf_get_sdt_probe_offsets(int fd, const char *provider_name, const char *probe_name, uint64_t **offsets, uint32_t *nb_probe)`.
- Dependencies/integration: wraps the `.cpp` implementation for use from C or C++ callers across shared-library boundaries via `LTTNG_EXPORT`.
- Risks/study notes: API is fd-based, so caller-owned descriptor lifetime and positioning must be considered; returned `offsets` allocation ownership is implied by the implementation but not documented here.
