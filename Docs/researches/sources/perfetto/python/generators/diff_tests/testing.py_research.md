# Research: sources/perfetto/python/generators/diff_tests/testing.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/testing.py`
Purpose: the DSL layer for authoring diff tests and representing trace/query/output variants.

Important symbols/configuration: lightweight dataclasses such as `Path`, `DataPath`, `Metric`, `MetricV2SpecTextproto`, `StructuredQuery`, `Json`, `Csv`, `TextProto`, `BinaryProto`, `SimpleperfProto`, `Systrace`. `DiffTestBlueprint` bundles a trace, query, expected output, optional `TraceInjector`, register-files directory, and module dependencies. `TestSuite.fetch()` reflects over `test_*` methods to collect blueprints.

Dependencies/integration: foundational module for loader/executors/generator. `PrintProfileProto()` is a custom post-processor for pprof binary-proto comparisons.

Risks/study notes: `StructuredQuery` relies on a “one of spec_file/spec_textproto” convention documented in comments but not enforced by a validator here. `TraceInjector.inject()` mutates matching trace packets by field name, so it depends on descriptor/runtime field presence and can silently mis-target if packet schema changes.
