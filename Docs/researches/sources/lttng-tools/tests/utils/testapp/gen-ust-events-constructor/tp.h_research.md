# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/tp.h`
**Purpose:** base tracepoint schema used by the constructor-order test programs. **Key symbols:** many zero-argument events covering across-unit/same-unit and before/after define/provider scenarios, plus string payload events `constructor_cplusplus` and `destructor_cplusplus`. **Deps/integration:** central shared provider name `tp`; other test units emit these events to describe execution order. **Risks/study:** this header encodes the test matrix itself, so event names are the main map for understanding which ordering case each source file exercises.
