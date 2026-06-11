# Research: sources/sysprof/src/sysprof/sysprof-symbol-label.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-symbol-label.c`
Purpose: GTK widget that renders a symbol name and annotates it with CSS classes based on symbol kind.
Important symbols/configuration: Child `GtkInscription *text`; property `symbol`; `kind_classes[]` maps `SysprofSymbolKind` enum ordinals to CSS class names; `set_symbol()` updates CSS class, label text, and suppresses updates when `_sysprof_symbol_equal()` says symbols are equivalent.
Dependencies/integration: Depends on internal symbol equality helper and public symbol APIs.
Risks/study notes: `kind_classes` assumes enum values align with array indices; stale CSS would result if enum ordering changes.
