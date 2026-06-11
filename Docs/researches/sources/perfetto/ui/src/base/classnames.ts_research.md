# Research: sources/perfetto/ui/src/base/classnames.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/classnames.ts`
- Purpose: fast class string joiner for HTML attributes.
- Important symbol: `classNames(...args)` where args can be `string | false | undefined | null`.
- Dependencies: none.
- Integration role: lightweight alternative to a general-purpose classnames library.
- Risks: intentionally treats empty string as falsy and drops it; optimized string concatenation may be less flexible than array-based logic.
- Study notes: returns `undefined` instead of `''` when nothing survives filtering.
