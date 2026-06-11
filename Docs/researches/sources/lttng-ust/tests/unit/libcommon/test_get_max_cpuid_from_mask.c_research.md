# Research: sources/lttng-ust/tests/unit/libcommon/test_get_max_cpuid_from_mask.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/libcommon/test_get_max_cpuid_from_mask.c`
Purpose: TAP unit test for mask-string parsing. Important symbols: `parse_test_data[]` covering invalid/valid masks with and without trailing newline, `get_max_cpuid_from_mask`; deps: `tap.h`, `common/smp.h`. Integration role: pure parser correctness test for CPU-mask maximum extraction; study note: boundary/error cases dominate this file.
