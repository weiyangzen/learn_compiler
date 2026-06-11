# Research: sources/perfetto/ui/src/base/chunked_task.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/chunked_task.ts`
- Purpose: cooperative task chunking around the browser Scheduler API with fallbacks.
- Important symbols: global `Scheduler` declaration, `postTask`, `yieldTask`, `ChunkedTaskContext`, `deferChunkedTask`, `createChunkedTaskContext`.
- Dependencies: browser globals `scheduler`, `setTimeout`, `performance.now`.
- Integration role: lets long-running UI work periodically yield to avoid blocking frames/input.
- Risks: fallback timing is coarse; `postTask` ignores returned promises/errors from callbacks; budget logic depends on monotonic `performance.now()`.
- Study notes: default work budget is 4 ms; `deferChunkedTask` first moves work into a new task, then exposes `shouldYield()`/`yield()` for cooperative loops.
