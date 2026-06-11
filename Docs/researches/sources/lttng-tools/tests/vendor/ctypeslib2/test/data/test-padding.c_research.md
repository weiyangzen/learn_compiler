# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-padding.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-padding.c`
Purpose: padding/layout fixture for packed and unpacked structs, pointer-containing structs, nested records, and a typedef’d bitfield struct. It stresses synthesized `PADDING_n` fields and target-dependent alignment.

Integration: used heavily by `test_record.py` to compare exact padding offsets and sizes on x86 vs x86_64. It is the main fixture for `_make_padding()` behavior.
