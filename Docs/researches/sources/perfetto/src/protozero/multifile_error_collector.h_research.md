# Research: sources/perfetto/src/protozero/multifile_error_collector.h

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/multifile_error_collector.h`
Purpose: declaration of `MultiFileErrorCollectorImpl`, a thin adapter over `google::protobuf::compiler::MultiFileErrorCollector`. Important configuration: protobuf-version-dependent virtual override set, plus `<string_view>` use for new protobuf APIs. Integration role: compatibility shim for protoc/importer code across protobuf releases.
