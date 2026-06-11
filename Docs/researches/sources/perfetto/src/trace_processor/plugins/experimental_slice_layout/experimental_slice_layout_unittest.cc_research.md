# Research: sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout_unittest.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout_unittest.cc`
Unit tests exercise layout behavior by building synthetic `SliceTable` contents and checking rendered ASCII occupancy. Key helpers are `ToVis`, `ExpectOutput`, and `Insert`, where `Insert` recomputes `depth` from `parent_id` chains before inserting rows. Dependencies include `ExperimentalSliceLayout`, generated slice/track/layout tables, `Dataframe`, `StringPool`, and gTest/gMock. Integration role: this is the best visible spec for algorithm behavior across nesting, multiple tracks, track gaps, filtering, and the “previous group fully nested” corner case. Risks/study notes: tests validate output shape, not cache behavior or failure paths; `Run({SqlValue::String("1,2")})` shows the SQL interface expects a string-encoded track-id list.
