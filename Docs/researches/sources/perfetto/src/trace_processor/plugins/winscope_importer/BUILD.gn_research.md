# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/BUILD.gn

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/BUILD.gn`
- Purpose: GN wiring for the Winscope importer plugin and its unit tests.
- Important configuration: guarded by `assert(enable_perfetto_winscope)`; main target is `source_set("winscope_importer")`; descriptor generation via `perfetto_cc_proto_descriptor("gen_cc_winscope_descriptor")`; tests in `perfetto_unittest_source_set("unittests")`.
- Dependencies: broad linkage across trace processor core/importers/storage/tables plus Android Winscope proto targets.
- Integration role: collects all Winscope parsing, geometry, tracking, and module sources into a plugin-consumable unit.
- Risks: source list is the authoritative manifest; missing a file here silently drops functionality from the build; feature gate means code is unavailable unless `enable_perfetto_winscope` is on.
- Study notes: test target is selective, focused on geometry/visibility/extractor/protolog/windowmanager helpers rather than every parser.
