# Research: sources/lttng-ust/tests/unit/ust-elf/ust-elf.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/ust-elf/ust-elf.c`
Purpose: TAP test for ELF helpers retrieving memory size, build ID, debug link metadata, and PIC status across multiple architectures and artifact types. Important symbols: `test_elf`, `test_pic`, fixed expected memsz/build-id/CRC constants, `lttng_ust_elf_*` APIs; deps: `common/elf.h`, TAP. Integration role: high-value ABI/tooling regression suite for binary introspection logic; risk/study note: this test depends on exact fixture bytes, so any rebuild of fixtures would require synchronized constant updates.
