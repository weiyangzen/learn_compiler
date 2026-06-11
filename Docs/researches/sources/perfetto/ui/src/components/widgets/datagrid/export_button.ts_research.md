# Research: sources/perfetto/ui/src/components/widgets/datagrid/export_button.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/export_button.ts`
Purpose: Export UI for copying or downloading grid data in TSV, Markdown, or JSON. Important symbols: `DataGridExportButton`, `ExportFormat`, internal `ActionButtonHelper`; copy actions show transient working/done feedback and downloads use fixed filenames/extensions. Dependencies/integration: invoked from `datagrid.ts`, uses `PopupMenu`, `MenuItem`, `Button`, `download`, and `copyToClipboard`. Risks/study notes: export content generation is delegated entirely to caller; filenames are generic and not dataset-specific.
