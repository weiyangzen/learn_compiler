# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-tp.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-nevents-tp.h`
**Purpose:** schema defining five similarly-shaped events (`tptest1`..`tptest5`) for count/throughput-oriented tests. **Key symbols:** repeated integer/array/sequence/string/float field layouts across five event names. **Deps/integration:** consumed by `gen-ust-nevents.cpp`. **Risks/study:** duplicated layouts make it easy to isolate per-event enablement/selection logic from payload-shape issues.
