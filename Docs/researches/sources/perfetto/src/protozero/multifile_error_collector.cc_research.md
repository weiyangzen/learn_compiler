# Research: sources/perfetto/src/protozero/multifile_error_collector.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/multifile_error_collector.cc`
Purpose: protobuf importer error collector implementation that logs compiler/import errors via `PERFETTO_ELOG`. Important logic: API split on `GOOGLE_PROTOBUF_VERSION >= 4022000`, using `RecordError`/`RecordWarning` for newer protobuf and `AddError`/`AddWarning` for older versions. Integration/risk notes: this is logging-only, with no accumulation or structured reporting, so callers cannot inspect collected diagnostics beyond emitted logs.
