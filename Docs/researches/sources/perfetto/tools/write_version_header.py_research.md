# Research: sources/perfetto/tools/write_version_header.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/write_version_header.py`
- Purpose: emits generated version artifacts for C++ and TypeScript from `CHANGELOG` plus git revision state.
- Important symbols/config: `get_latest_release()` scans the first matching `vN.M` line; `get_git_sha1()` supports env override `PERFETTO_VERSION_HEADER_OVERRIDE_SCM_REVISION`; outputs `PERFETTO_VERSION_STRING()` / `PERFETTO_VERSION_SCM_REVISION()` macros or TS constants.
- Dependencies/integration: used by GN/Soong/Bazel genrules and by the UI build (`build.mjs`) to derive versioned output directories.
- Risks/study notes: changelog parsing is positional and format-sensitive; bazel note explicitly says `PROJECT_ROOT` is inaccurate there, so callers likely rely on `--changelog`/working directory; `write_if_unchanged()` avoids needless rebuild churn.
