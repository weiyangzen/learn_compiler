# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-nevents.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents.cpp`
**Purpose:** configurable generator that emits five events per loop iteration, with the same file-based synchronization hooks as `gen-ust-events.cpp`. **Key symbols/config:** getopt long options for iteration count, waits, and sync files; loop emits `tptest1`..`tptest5` each round. **Deps/integration:** uses `signal-helper.hpp`, `utils.h`, byte-order conversion, and in-process schema definition from `gen-ust-nevents-tp.h`. **Risks/study:** also aborts on positional args; because five events are emitted per iteration, expected trace counts should be reasoned about in multiples of five.
