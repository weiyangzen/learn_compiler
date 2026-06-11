# Research: sources/perfetto/python/tools/code_format_ui.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_ui.py`
Purpose: UI-source formatter wrappers for Prettier and ESLint.

Important symbols/configuration: `node_env()` prepends `tools` to `PATH`. `Prettier` filters to `ui/` files and applies `ui/.prettierignore`. `Eslint` requires an existing `out/ui` build because generated dependencies must exist.

Dependencies/integration: depends on `node_modules/.bin/prettier` and `eslint` inside `ui/`, plus the common formatter framework.

Risks/study notes: ESLint’s build prerequisite is easy to miss; both wrappers rely on repo-relative execution from the UI directory.
