# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_bitfield.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_bitfield.py`
Purpose: targeted regression suite for bitfield layout on x86 and x86_64 using `test-bitfield.c`. It compares generated ctypes sizes and offsets against clang and includes a specific known-bad `char` bitfield case.

Integration: primary consumer of record-fixup behavior. Study note: the expected-failure/disabled comments align closely with hacks in `_fixup_record_bitfields_type()`.
