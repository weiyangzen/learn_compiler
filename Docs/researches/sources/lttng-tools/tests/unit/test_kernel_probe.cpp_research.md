# Research: sources/lttng-tools/tests/unit/test_kernel_probe.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_kernel_probe.cpp`
- Purpose: verifies kernel probe location objects for address and symbol+offset forms, including getters, type tags, serialization/deserialization, and equality.
- Important symbols: `lttng_kernel_probe_location_address_create()`, `..._symbol_create()`, `..._get_type()`, `..._serialize()`, `..._create_from_payload()`, `NUM_TESTS 24`.
- Dependencies: kernel probe internal/public headers and payload serialization helpers.
- Integration role: protects the binary representation and typed accessor behavior of probe locations used later by kprobe event rules.
- Risks/study notes: coverage is narrow and positive-path only; invalid values, malformed payloads, and boundary offsets are not exercised.
