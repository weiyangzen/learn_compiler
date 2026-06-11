# Research: sources/perfetto/src/trace_processor/metrics/sql/android/process_metadata.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_metadata.sql`
Wraps the included `android.process_metadata` module with compatibility aliases and helper functions. Key symbols are `process_metadata_table`, `process_metadata_proto(upid)`, `process_metadata`, and `is_process_debuggable(process_name)`; final protos include name, UID/user info, PID, kernel-task flag, and optional package metadata. Integration role is common process-enrichment infrastructure used by many Android metrics; study note: `is_process_debuggable` returns the first matching process name, so name collisions are possible.
