# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-bitfield.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-bitfield.c`
Purpose: dense fixture for bitfield layout/pathology coverage. It defines many structs (`bytes4`, `bytes3`, `complex*`, `anonfield*`) covering packed bitfields, anonymous bitfields, mixed-width fields, and cases where ctypes packing diverges from compiler layout.

Integration role: directly exercises `_fixup_record_bitfields_type()` and padding logic in `cursorhandler.py`. Study note: comments describe expected compiler behavior and known ctypes mismatch cases; this file is effectively the specification for several record-layout hacks.
