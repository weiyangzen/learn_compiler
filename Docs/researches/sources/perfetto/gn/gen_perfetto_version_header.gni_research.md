# Research: sources/perfetto/gn/gen_perfetto_version_header.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/gen_perfetto_version_header.gni`
Template wrapper around `tools/write_version_header.py` for emitting version headers or TS files from `CHANGELOG`, optionally including git revision data if `.git` is available and enabled. Important knobs are `_has_git`, `perfetto_enable_git_rev_version_header`, and optional `cpp_out`/`ts_out`. Integration role is shared version stamping for C++ and UI surfaces; risk is environment sensitivity because git availability changes output behavior.
