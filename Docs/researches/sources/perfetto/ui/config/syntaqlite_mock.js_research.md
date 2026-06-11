# Research: sources/perfetto/ui/config/syntaqlite_mock.js

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/config/syntaqlite_mock.js`
- Purpose: CommonJS Jest stub for `syntaqlite`, whose real package is ESM-only.
- Important symbols: exports a minimal `Engine` class via `module.exports = {Engine}`.
- Dependencies/integration: allows unit tests to import modules that depend on `syntaqlite` without loading the real formatter/runtime.
- Risks/study notes: deliberately incomplete; any test that needs real `syntaqlite` behavior will silently get a dummy type instead.
