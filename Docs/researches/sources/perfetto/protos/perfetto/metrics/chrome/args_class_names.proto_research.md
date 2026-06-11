# Research: sources/perfetto/protos/perfetto/metrics/chrome/args_class_names.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/args_class_names.proto`
Purpose: records class names observed in the trace `args` table, grouped by package/version. Key symbols: `ChromeArgsClassNames` and nested `ChromeArgsClassNamesPerVersion` with `package_name`, `version_code`, and repeated `class_name`. Dependencies/integration: surfaced via the Chrome extension registry. Risks/study notes: list semantics are deobfuscation/support-oriented, not normalized; repeated strings can grow large for heavily instrumented builds.
