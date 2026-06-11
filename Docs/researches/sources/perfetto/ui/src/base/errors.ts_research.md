# Research: sources/perfetto/ui/src/base/errors.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/errors.ts`
- Purpose: normalizes arbitrary JS error shapes into messages and selectively suppresses known cache errors.
- Important symbols: `getErrorMessage`, `ignoreCacheUnactionableErrors`, internal `ErrorLikeObject`.
- Dependencies: local `exists`.
- Integration role: shared error formatting and cache-error filtering layer.
- Risks: string matching on `'UnknownError'` is broad; object-stringification fallback may hide non-enumerable details.
- Study notes: handles raw strings, `Error.message`, nested `error.message`, and opaque objects.
