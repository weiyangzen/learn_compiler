# Research: sources/perfetto/src/trace_processor/storage/stats.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage/stats.h`
- Purpose: compile-time registry for trace/import analysis statistics, including metadata such as severity, source, scope, and human descriptions.
- Important symbols/configuration: huge `PERFETTO_TP_STATS` macro list; enums `Type`, `Severity`, `Source`, `Scope`, `KeyIDs`; arrays `kNames`, `kTypes`, `kSeverities`, `kSources`, `kScopes`, `kDescriptions`; scope macros similar to metadata.
- Dependencies: standard headers only; semantic consumers live elsewhere.
- Integration role: drives the stats table schema/meaning and user-facing reporting of parse errors, data loss, informational counters, and trace-quality diagnostics.
- Risks: ordinal stability matters because all property arrays are parallel. The file is large and comment-rich, so inconsistent edits can easily desynchronize descriptions or intended severity/scope from actual usage. Some comments note temporary severity downgrades and global-scope compromises.
- Study notes: this file is more data manifest than algorithmic code; read it as a taxonomy of trace processor failure/reporting modes.
