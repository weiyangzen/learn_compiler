# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a.h`
**Purpose:** tracepoint schema for archive-provided C++ constructor/destructor events. **Key symbols:** provider `tp_a`, events `constructor_cplusplus_provider_static_archive` and `destructor_cplusplus_provider_static_archive`, each carrying `const char *msg` as `ctf_string`. **Deps/integration:** includes `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>` using the standard multi-read/`TRACEPOINT_INCLUDE` pattern. **Risks/study:** schema is ABI-relevant for event metadata; note that payload shape is just a single string.
