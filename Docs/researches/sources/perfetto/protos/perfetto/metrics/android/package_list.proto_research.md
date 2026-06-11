# Research: sources/perfetto/protos/perfetto/metrics/android/package_list.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/package_list.proto`
Purpose: stores Android package metadata observed in the trace context. Key symbols: `AndroidPackageList.Package` with `package_name`, `uid`, and `version_code`; top-level repeated `packages`. Dependencies/integration: imported by `TraceMetrics` as `android_package_list`; also conceptually feeds process/package correlation elsewhere. Risks/study notes: intentionally minimal schema, so no signatures/debuggable flags here; `uid` and `version_code` are `int64`, which matches broad Android usage but makes downstream JSON/type handling worth checking.
