# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation_unittest.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation_unittest.cc`
Purpose: exercises visibility flag propagation and size gating. The helper `ComputeVisibility` composes `ExtractViewsTopToBottom` with `VisibilityComputation`, and tests verify root visibility, parent propagation, zero-size behavior, and invisibility due to `visibility() != 0`. Integration role is to pin the exact semantics encoded in `Compute()`, especially the distinction between “visibility flag set” and “actually visible”. Risks/study: tests do not cover malformed hierarchies or ordering assumptions.
