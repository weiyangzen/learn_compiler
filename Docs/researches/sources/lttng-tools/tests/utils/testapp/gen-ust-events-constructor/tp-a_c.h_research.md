# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a_c.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp-a_c.h`
**Purpose:** C tracepoint schema for static-archive constructor/destructor events without payloads. **Key symbols:** provider `tp_a_c`, events `constructor_c_provider_static_archive` and `destructor_c_provider_static_archive`, plus `extern "C"` guards. **Deps/integration:** used by both C and C++ callers. **Risks/study:** the closing comment references `_TRACEPOINT_TP_A_H` instead of `_TRACEPOINT_TP_A_C_H`, which is cosmetic; otherwise this is the payload-free archive schema.
