# Research: sources/perfetto/ui/src/base/brand.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/brand.ts`
- Purpose: simple TypeScript nominal-typing helper.
- Important symbol: `Brand<T, V extends string> = T & {__type: V}`.
- Dependencies: type-only, no runtime code.
- Integration role: gives otherwise-compatible structural types distinct identities.
- Risks: brand exists only at compile time; unsound casts can bypass it easily.
- Study notes: marker property is `__type`, so any manual object construction matching it can satisfy the type.
