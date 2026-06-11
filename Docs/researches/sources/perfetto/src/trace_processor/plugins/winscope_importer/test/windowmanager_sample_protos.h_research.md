# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_sample_protos.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_sample_protos.h`
- Purpose: synthesizes serialized WindowManager trace-entry protos for unit tests.
- Important symbols: factory methods for each hierarchy scenario, shared helpers `AddRoot` and `AddGrandchild`.
- Dependencies: protozero heap-buffer builders and multiple WindowManager/display/layout pbzero proto types.
- Integration role: reusable test-fixture source for hierarchy walker tests.
- Risks: samples are intentionally narrow and may not reflect full production proto variability.
- Study notes: methods encode naming/shape conventions directly, making the test cases easy to read without external binary fixtures.
