# Research: sources/perfetto/src/trace_processor/importers/archive/BUILD.gn

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/BUILD.gn`
- Purpose: GN target definition for the archive importer module.
- Important symbols/config: source set `archive` includes gzip/tar/zip readers plus `archive_entry`; depends on `util:gzip`, `util:zip_reader`, `util:trace_type`, `android_bugreport`, and common forwarding/storage pieces.
- Integration role: archive readers are linked into trace-processor import flow so container formats can fan out to underlying parsers.
- Risks/study notes: dependency on `../android_bugreport` is important because ZIP import can special-case bugreports instead of treating members as independent traces.
