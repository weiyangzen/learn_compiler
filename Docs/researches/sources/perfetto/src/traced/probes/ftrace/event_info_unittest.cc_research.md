# Research: sources/perfetto/src/traced/probes/ftrace/event_info_unittest.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/event_info_unittest.cc`
Tests the initialization contract for static event/common-field metadata plus the type-translation matrix. `GetStaticEventInfoValidations` and `GetStaticCommonFieldsInfoValidations` assert the split between compile-time-populated fields and runtime-zeroed fields; `SetTranslationStrategyValidations` checks representative successful and failed mappings. Dependencies are the public headers and gtest/gmock. Integration role: these tests guard the assumptions consumed by `ProtoTranslationTable` and any code that later fills offsets/sizes/types from tracefs formats. Risk coverage is partial: they verify invariants and a few mapping cases, not full exhaustiveness across every `FtraceFieldType` branch.
