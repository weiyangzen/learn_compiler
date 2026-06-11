# Research: sources/perfetto/ui/src/test/canvas_renderer.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/canvas_renderer.test.ts`
- Purpose: validates Canvas 2D fallback rendering when WebGL is disabled via feature flags.
- Important setup: visit `/?testing=1`, write `perfettoFeatureFlags` with `webglRendering: 'OVERRIDE_FALSE'`, then open `synth_1.pb`.
- Integration role: E2E guard for non-WebGL environments and feature-flag handling.
- Risk/study note: depends on localStorage flag schema staying stable.
