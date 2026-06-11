# Research: sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.cc`
Implements structured import-time logging: each call increments a stat and inserts a row into `TraceImportLogsTable`, optionally attaching args through a fresh `ArgsTracker`. `RecordTokenizationError`, `RecordParserError`, `RecordCollectionError`, and `RecordAnalysisError` are thin wrappers over `RecordImportLog`, differing only in whether `ts` or `byte_offset` is populated. Integration role is dual-path observability: aggregate counters via `StatsTracker` plus row-level diagnostics in storage. Risk is caller quality: the API accepts arbitrary stat keys and free-form args, so disambiguation depends on disciplined use.
