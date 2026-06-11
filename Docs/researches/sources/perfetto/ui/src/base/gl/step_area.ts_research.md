# Research: sources/perfetto/ui/src/base/gl/step_area.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/step_area.ts`
- Purpose: WebGL2 instanced renderer for step-area charts with fill alpha and range indicator strokes.
- Important symbols: `StepAreaBatch`, `createStepAreaProgram`, shader pipeline splitting data transform and DPR transform.
- Dependencies: `Transform2D`, `StepAreaBuffers`, GL helpers.
- Integration role: GPU path for counter/frequency-style tracks rendered as filled step functions.
- Risks: uses `gl.blendEquation(gl.MAX)` temporarily, so state restoration matters; `uploadBuffer` uploads full arrays, not trimmed by `count`, unlike other GL batches. No resource disposal.
- Study notes: each instance renders a full-height quad and lets the fragment shader discard irrelevant pixels, simplifying crisp stroke/fill behavior.
