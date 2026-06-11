# Research: sources/perfetto/src/trace_processor/importers/common/BUILD.gn

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/BUILD.gn`
Purpose: central build manifest for the common trace-processor importer infrastructure.

Important symbols/configuration:
- `source_set("common")` aggregates a large collection of trackers, translation tables, clock logic, mapping logic, and shared headers.
- Separate source sets split parser-only types, stats tracking, synthetic TID header, V8 profile parser, and unit tests.
- Public deps expose clock/proto parsing helpers to downstream users.

Dependencies/integration:
- Pulls in storage, sorter, tables, types, ELF/build-id utilities, and protozero-generated trace/common/profiling protos.
- `unittests` target depends on `:common` plus gtest/gmock.

Risks/study notes:
- This target is a broad coupling point; changing headers here affects many importers.
- Duplicate `../../sorter` entry in `deps` is harmless but signals some manifest churn.
- The split between `public_deps` and `deps` matters for downstream include visibility.
