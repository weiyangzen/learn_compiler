# Research: sources/perfetto/protos/perfetto/trace/android/view/viewrootimpl.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/viewrootimpl.proto`
Purpose: snapshot of `ViewRootImpl`. Key symbols: visibility/layout/drawing state, frames/insets, `WindowLayoutParamsProto`, corner radii, deprecated cutout field. Dependencies: imports rect, corner radii, display cutout, and window layout params protos. Integration role: important client-side view hierarchy root state in IME/Winscope traces. Risks/study: some complex fields remain raw strings (`last_window_insets`, `soft_input_mode`), limiting strict analysis.
