# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-tp.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-tp.h`
**Purpose:** main schema stress-test for UST metadata and field encodings. **Key symbols:** enums `tptest_enum` and `tptest_multi_range_enum`; event `tptest` with integer, network-order, array, sequence, string, float, and enum fields; `LTTNG_UST_TRACEPOINT_EVENT` blob variants; terminal `end` event. **Deps/integration:** mixes legacy `TRACEPOINT_EVENT` and newer `LTTNG_UST_TRACEPOINT_EVENT` APIs to exercise metadata generation and payload decoding paths. **Risks/study:** this header is ABI-heavy; when studying failures, map them by field macro family rather than by application logic.
