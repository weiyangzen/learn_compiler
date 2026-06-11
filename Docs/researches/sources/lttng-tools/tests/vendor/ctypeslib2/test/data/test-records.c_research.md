# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records.c`
Purpose: broad record fixture covering packed/unpacked structs, self- and forward-referential pointers, arrays, enums, typedef’d records, bitfields, packed typedef’d structs, forward declarations, and a flexible-array-like field. It is the suite’s core structural dataset.

Integration: many tests use it for size, offset, include, ordering, and cross-arch checks. Study note: this file exercises nearly every major record and typedef path in both handlers.
