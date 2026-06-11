# Research: sources/lttng-ust/tests/utils/utils.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tests/utils/utils.sh`
- Purpose: shared shell bootstrap for test scripts, setting canonical source/build directories and normalized OS type.
- Important symbols/config: exports `UST_TESTS_SRCDIR`, `UST_TESTS_BUILDDIR`, `UST_OS_TYPE`; prefers resolved absolute path via `readlink -f`; uses `set -u`.
- Dependencies/integration: meant to be sourced by shell tests before they reference test assets or build artifacts.
- Risks/study notes: OS normalization is intentionally coarse (`linux`, `darwin`, `mingw`, `cygwin`, `freebsd`, `unsupported`); if `readlink -f` is absent, relative paths remain.
