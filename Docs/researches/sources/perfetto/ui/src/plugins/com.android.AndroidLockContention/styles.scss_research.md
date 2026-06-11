# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/styles.scss

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/styles.scss`
- Purpose: styling for the lock-owner details panel, including toolbar, selected rows, cards, callouts, and monospace metadata.
- Key symbols/config: BEM-style namespace `.pf-lock-owner-panel__*`; uses Perfetto CSS variables with fallback literals.
- Dependencies: consumed by the plugin entrypoint via `import './styles.scss';`.
- Integration role: gives visual structure to the custom details panel, especially selection highlighting and card layout.
- Risks/study notes: mostly presentation-only; several utility classes (`__bold`, `__muted`, `__action-text`) are defined but not obviously referenced in the visible TS.
