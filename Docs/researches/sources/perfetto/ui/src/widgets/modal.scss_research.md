# Research: sources/perfetto/ui/src/widgets/modal.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/modal.scss`
- Purpose: fullscreen/nested modal backdrop/dialog styling plus fade animations and utility blocks for logs/textareas.
- Key symbols/config: `modalFadeIn`, `modalFadeOut`, `.pf-modal-backdrop`, `.pf-modal-dialog`, `-valign-top`, and helper classes like `.pf-modal-logs`.
- Dependencies/integration: expected by `Modal` and `showModal()` flows.
- Risks/study: backdrop/dialog classes are prefixed `pf-`, which matters because close-on-backdrop logic in `modal.ts` checks class names.
