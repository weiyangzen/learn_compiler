# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str-tp.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str-tp.h`
**Purpose:** simple schema for repeated string events. **Key symbols:** `TRACEPOINT_EVENT(tp, the_string, ...)` carrying loop index, argument index, and string payload. **Deps/integration:** supports `gen-ust-nevents-str.cpp`. **Risks/study:** field type naming is simple enough to use as a minimal string-event baseline.
