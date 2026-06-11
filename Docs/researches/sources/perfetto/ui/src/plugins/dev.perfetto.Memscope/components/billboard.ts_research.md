# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/billboard.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/billboard.ts`
Purpose: Mithril stat-card component for prominent memory numbers plus optional delta/description. Important symbols are `BillboardAttrs` and `Billboard`; `delta` direction is inferred from a leading `+`/`-`, and optional `color` tints background via CSS `color-mix`. Dependencies: Mithril plus `billboard.scss`; it expects callers to pass value/unit children, often via `billboardKb()`. Integration role: used in dashboard/profile/system/page-cache views for summary metrics. Risk/study note: comments mention a “left border” accent, but the implementation only changes background; if visual differentiation is expected elsewhere, that mismatch matters.
