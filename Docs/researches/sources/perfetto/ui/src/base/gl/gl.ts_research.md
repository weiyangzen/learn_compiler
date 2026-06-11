# Research: sources/perfetto/ui/src/base/gl/gl.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/gl.ts`
- Purpose: strict WebGL helper wrappers that throw instead of returning nullable/sentinel values.
- Important symbols: `createShader`, `createBuffer`, `createTexture`, `getUniformLocation`, `getAttribLocation`, `compileShader`, `linkProgram`, `createProgram`.
- Dependencies: WebGL2 API only.
- Integration role: shared low-level utility layer for all GL renderer modules.
- Risks: `createProgram` does not delete shaders after linking; error messages are helpful but resource cleanup on failures is partial.
- Study notes: `getUniformLocation` and `getAttribLocation` enforce that shader symbols must survive optimization or code must handle failure earlier.
