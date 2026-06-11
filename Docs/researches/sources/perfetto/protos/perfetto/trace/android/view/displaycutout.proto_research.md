# Research: sources/perfetto/protos/perfetto/trace/android/view/displaycutout.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/displaycutout.proto`
Purpose: structured display cutout/waterfall inset description. Key symbols: `DisplayCutoutProto` with overall insets, per-side bounds, waterfall insets, `side_overrides`, and reserved old bounds field. Dependencies: imports `graphics/rect.proto`. Integration role: reused in display info, insets state, view root, and WM traces. Risks/study: schema reflects a newer split-bounds model; reserved field 2 preserves compatibility with older single-bounds encoding.
