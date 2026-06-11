# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-so.h`
**Purpose:** tracepoint schema for shared-library C++ constructor/destructor events with string payloads. **Key symbols:** provider `tp_so`, events `constructor_cplusplus_provider_shared_library` and `destructor_cplusplus_provider_shared_library`. **Deps/integration:** same standard LTTng header structure as `tp-a.h`. **Risks/study:** metadata mirrors archive schema closely, making archive/shared differences mostly a linkage/runtime concern.
