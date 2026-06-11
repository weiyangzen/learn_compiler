# Research: sources/perfetto/src/trace_processor/core/util/sort_unittest.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/core/util/sort_unittest.cc`
- Purpose: correctness tests for radix sorting utilities across numeric, struct, odd-width-key, stability, and string cases.
- Important symbols/tests: `RadixSort.SmokeTest`, `LargeRandomTest`, `StructSort`, `OddKeyWidth`, `Stability`; `MsdRadixSort.SmokeTest`, `LargeRandomStringTest`, `SingleElementBuckets`.
- Dependencies: `perfetto/ext/base/endian.h`, `perfetto/ext/base/string_utils.h`, and GTest/GMock matchers.
- Integration role: codifies the intended API contract around scratch/counts buffers, stable behavior for LSD sort, and lexicographic ordering for MSD string sort.
- Risks: numeric tests are mixed about endianness: `LargeRandomTest` converts to big-endian before sort, but `SmokeTest` and `StructSort` sort native-endian integers directly. That leaves the externally visible contract somewhat ambiguous and may mask portability issues on different host endianness.
- Study notes: `OddKeyWidth` confirms the 16-bit-pass loop plus final 8-bit pass design; `Stability` explicitly validates preservation of equal-key order via the `value` field.
