# Research: sources/perfetto/ui/src/base/number_format.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/number_format.ts`
Purpose: central numeric/unit formatter that dispatches by unit string or alias via `formatNumber()`. Important symbols: `FORMATTERS`, `UNIT_ALIASES`, `formatStandard`, `formatBytes`, `formatSeconds`, `toEngineeringNotation`, and legacy `toLabelAndPrefix`; all rely on prefix tables plus 3-significant-figure `fmt()`. Dependencies/integration: standalone utility for UI-facing display strings. Risks/study notes: byte formatting is explicitly decimal, not IEC; seconds only allow sub-second SI prefixes; fallback behavior is engineering notation for unsupported ranges/units, and `W` formatting yields `KW` rather than `kW` because prefixes use uppercase `K`.
