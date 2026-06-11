# Research: sources/llvm-project/llvm/lib/Transforms/Utils/EscapeEnumerator.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/EscapeEnumerator.cpp`
- Purpose: enumerates all escape points from a function, including normal returns/resumes and, optionally, implicit exceptional exits from throwing calls.
- Important symbols: `EscapeEnumerator::Next`, `getDefaultPersonalityFn`.
- Key behavior: first yields insertion points at existing `return`/`resume`/terminating-musttail-call sites. If exception handling is requested and the function may throw, it synthesizes a cleanup landing pad/resume block and rewrites throwing `call`s into `invoke`s targeting that cleanup.
- Dependencies: EH personality helpers, `changeToInvokeAndSplitBasicBlock`, module target triple, and optional dominator-tree updating via `DTU`.
- Integration role: helper for transforms/instrumentation that need to inject code on every function exit path, including unwinding paths that are not already explicit.
- Risks: scoped EH personalities are rejected with `report_fatal_error`, and musttail calls are excluded from invoke conversion. Rewriting calls into invokes is a substantial CFG mutation with downstream analysis consequences.
- Study notes: `Next()` is stateful: repeated calls walk explicit exits first, then possibly create one shared exceptional exit and return an insertion point there.
