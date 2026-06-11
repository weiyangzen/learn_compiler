# Research: sources/perfetto/ui/src/base/color.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/color.ts`
- Purpose: immutable color library covering HSL/HSLuv representations, RGB/hex conversion, CSS serialization, and packed RGBA generation.
- Important symbols: `Color` interface; abstract `HSLColorBase`; concrete `HSLColor` and `HSLuvColor`; helpers `hslToRgb`, `hexToRgb`, `rgbToHsl`, `colorCompare`.
- Dependencies: external `hsluv` package and local numeric `clamp`.
- Integration role: core UI color manipulation layer; also emits packed `0xRRGGBBAA` values consumed by renderers.
- Risks: packed RGBA uses JS bitwise ops on signed 32-bit numbers, so values may appear negative numerically even though bit patterns are intentional. `hexToRgb` silently returns zeros for malformed lengths. HSLuv path floors channels while HSL path rounds.
- Study notes: immutability is central; derived fields like `cssString`, `rgba`, and `perceivedBrightness` are precomputed in constructors for hot-path use.
