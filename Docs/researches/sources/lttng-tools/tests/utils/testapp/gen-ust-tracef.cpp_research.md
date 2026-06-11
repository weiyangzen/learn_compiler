# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-tracef.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-tracef.cpp`
**Purpose:** test app for `tracef()`-style formatted UST events rather than typed tracepoint schemas. **Key symbols:** `tracef("Test message %d with string \"%s\"", i, str)`, optional initial sync file via local `create_file`, and `should_quit`. **Deps/integration:** uses `<lttng/tracef.h>` and `signal-helper.hpp`, not the tracepoint header macros. **Risks/study:** unlike the other apps, argument parsing is positional and much simpler; this is useful to contrast tracef instrumentation with schema-based probes.
