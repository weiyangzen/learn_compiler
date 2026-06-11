# Research: sources/perfetto/ui/src/base/disposable_polyfill.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/disposable_polyfill.ts`
- Purpose: polyfills `Symbol.dispose` and `Symbol.asyncDispose` for browsers lacking explicit resource management symbols.
- Important symbols: side-effectful assignments to `Symbol.dispose` / `Symbol.asyncDispose`.
- Dependencies: global `Symbol`.
- Integration role: foundational compatibility layer for `using`, `DisposableStack`, and RAII helpers elsewhere in `base`.
- Risks: mutates built-in `Symbol`; uses `@ts-ignore` rather than formal typings.
- Study notes: intentionally minimal; does not polyfill full stack classes, only the well-known symbols.
