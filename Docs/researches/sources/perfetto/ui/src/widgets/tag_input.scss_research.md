# Research: sources/perfetto/ui/src/widgets/tag_input.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tag_input.scss`
- Purpose: text-input-like container for inline chips plus editable tag entry.
- Key styling: flex-wrap chip row with optional left icon, themed hover/focus borders, and gap/padding aligned with text input styling.
- Integration: class names pair with `tag_input.ts`.
- Risks/study notes: input grows to fill remaining space; border transition variables depend on shared theme tokens.
