# Research: sources/perfetto/ui/src/base/dom_utils_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/dom_utils_unittest.ts`
- Purpose: exercises all major DOM helper behaviors under jsdom.
- Important coverage: containment directionality, `ref` search in self and descendants, HTMLElement narrowing failure on SVG, editable/non-editable inputs, nested textarea case, listener disposal idempotence.
- Dependencies: `vitest` mock types and DOM helpers.
- Integration role: documents expected cross-helper semantics for event/UI code.
- Risks: no `currentTargetOffset` coverage.
- Study notes: repeated disposal of returned listener disposable is expected to be harmless.
