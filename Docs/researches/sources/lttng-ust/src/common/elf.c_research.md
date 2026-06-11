# Research: sources/lttng-ust/src/common/elf.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/elf.c`
Purpose: lightweight ELF reader for metadata extraction without libelf. It opens an ELF via the project FD tracker, parses native or byte-swapped headers/program headers/section headers, computes in-memory size, finds GNU build IDs from `PT_NOTE`, and extracts `.gnu_debuglink` filename/CRC pairs. Integration role is symbol/debug-info correlation support for tracing and introspection. Risks: all parsing is manual and file-descriptor/lseek based, so malformed input handling and offset arithmetic are critical.
