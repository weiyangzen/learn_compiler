# Research: sources/perfetto/python/tools/check_imports.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/check_imports.py`
Purpose: static dependency policy checker for the TypeScript UI source tree.

Important symbols/configuration: `DEPS_ALLOWLIST` encodes allowed import graph edges; helper functions enumerate `.ts` files, normalize paths, infer plugin-declared dependencies from `static readonly dependencies`, parse imports, and emit graph or DOT output. `check_one_import()` enforces same-directory/subdirectory allowance, allowlist rules, node_modules wildcarding, and plugin dependency declarations.

Dependencies/integration: operates on `ui/src`, the filesystem, and regex-parsed import syntax. Used as a presubmit-style architectural boundary check.

Risks/study notes: import parsing is regex-based and only matches `import ... from '...'`; dynamic imports or unusual formatting are outside visible handling. Plugin dependency extraction can raise on ambiguous or unresolved declarations.
