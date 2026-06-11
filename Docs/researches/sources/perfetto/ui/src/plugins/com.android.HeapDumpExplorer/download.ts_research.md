# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/download.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/download.ts`
- Purpose: tiny browser helper to download a `Uint8Array` as a blob.
- Key symbols: `downloadBlob(name, data)`.
- Dependencies: DOM `Blob`, `URL.createObjectURL`, synthetic anchor click.
- Integration role: utility for exporting heap-explorer-generated binary artifacts.
- Risks/study notes: revokes the object URL immediately after click, which is usually fine in browsers but is the main lifecycle assumption here.
