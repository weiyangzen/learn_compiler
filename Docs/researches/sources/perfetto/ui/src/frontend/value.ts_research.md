# Research: sources/perfetto/ui/src/frontend/value.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/value.ts`
- Purpose: defines a small JSON-like view model and renderer for tree-based value inspection with optional buttons/context menus.
- Key symbols: `value()`, `maybeValue()`, `dict()`, `array()`, `renderDict()`, type guards `isArray/isDict/isStringValue`.
- Dependencies/integration: built on `Tree`/`TreeNode`, `PopupMenu`, and `Button`; likely reused by details panels or inspectors.
- Risks/study notes: keys are iterated with `Object.keys`, so property order is JS insertion order; arrays/dicts filter `null` but not `undefined`; file header contains a license-comment typo (`you may not use size file`).
