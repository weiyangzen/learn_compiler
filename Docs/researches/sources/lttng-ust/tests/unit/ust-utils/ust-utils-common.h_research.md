# Research: sources/lttng-ust/tests/unit/ust-utils/ust-utils-common.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/ust-utils/ust-utils-common.h`
Purpose: shared TAP test body for `lttng/ust-utils.h` macro/type-trait facilities. Important symbols: `NUM_TESTS 94`, tests for `lttng_ust_stringify`, `lttng_ust_is_signed_type`, `lttng_ust_is_integer_type`, `lttng_ust_is_pointer_type`; deps: `tap.h`, caller must include public utils header first. Integration role: reusable compile-and-run spec across C and C++; study note: because this is a header containing `main()`, include context matters.
