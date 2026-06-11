# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/format.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/format.ts`
- Purpose: formatting helpers for heap explorer sizes, hex ids, and positive/negative delta highlighting.
- Key symbols: `fmtSize`, `fmtHex`, `deltaBgClass`, `fmtDelta`, `fmtSizeDelta`, `deltaBgClassBytes`.
- Dependencies: none beyond JS/TS standard formatting.
- Integration role: centralizes size and delta presentation so multiple heap-explorer views can share thresholds and sign conventions.
- Risks/study notes: uses binary units (`KiB`, `MiB`, `GiB`); delta styling thresholds are in KB-equivalent ranges and intentionally asymmetric only by sign.
