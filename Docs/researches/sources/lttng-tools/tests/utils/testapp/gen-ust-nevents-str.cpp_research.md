# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-str.cpp`
**Purpose:** emits `the_string` events repeatedly, cycling through provided strings. **Key symbols:** `count`, `arg_i`, `tracepoint(tp, the_string, i, arg_i, argv[arg_i])`, and `should_quit` handling. **Deps/integration:** uses `signal-helper.hpp` and defines the schema in-process with `TRACEPOINT_DEFINE`. **Risks/study:** usage requires at least one count and two strings (`argc > 3`); negative count exits cleanly without emission.
