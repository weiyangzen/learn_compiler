# Research: sources/perfetto/ui/src/base/utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/utils.ts`
Purpose: assorted low-level type and object helpers. Important symbols: `exists`, `ExactlyOne`, `escapeCSSSelector`, `RequiredField`, `getOrCreate`, `createProxy`, `sleepMs`, `maybeUndefined`, `isNumeric`. Integration role: reused broadly across UI/state code. Risks/study notes: `createProxy()` binds override functions to the `overrides` object and base functions to `target`, which matters if methods rely on `this`.
