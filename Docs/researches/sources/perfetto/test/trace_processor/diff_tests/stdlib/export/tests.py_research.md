# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/export/tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/export/tests.py`
- Purpose/integration: golden diff tests for export-facing stdlib SQL, covering `export.to_firefox_profile`, `export.to_svg`, and `slices.with_context`; exercises high-level macros like `export_to_firefox_profile()`, `_svg_timeline!`, `_combine_track_svgs!`, and `_svg_timeline_with_counters!` against real trace fixtures.
- Risks/study notes: inline SVG goldens are extremely brittle to layout, text truncation, style, ordering, or float formatting changes; this file is a good map of the intended modular SVG pipeline from raw slices/thread states/counters to grouped track SVG output.
