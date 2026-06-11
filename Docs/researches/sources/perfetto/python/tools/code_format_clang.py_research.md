# Research: sources/perfetto/python/tools/code_format_clang.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_clang.py`
Purpose: formatter wrapper for C/C++/Proto sources using bundled `clang-format`.

Important symbols/configuration: `SKIP_PATHS` excludes generated syntaqlite artifacts. `ClangFormat` filters `['.cc', '.cpp', '.c', '.h', '.inc', '.proto']`, checks for `third_party/clang-format/clang-format`, and uses `--dry-run` or `-i`.

Dependencies/integration: plugs into `CodeFormatterBase`.

Risks/study notes: error hint points users to `tools/install-build-deps`. Paths are repo-relative and must match `CodeFormatterBase` output.
