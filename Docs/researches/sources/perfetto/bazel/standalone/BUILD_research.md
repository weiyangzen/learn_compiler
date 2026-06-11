# Research: sources/perfetto/bazel/standalone/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/standalone/BUILD`
- Purpose: exports `perfetto_cfg.bzl` from the standalone Bazel config package.
- Important configuration: only `exports_files(["perfetto_cfg.bzl"])`.
- Dependencies/integration: used by `perfetto_cfg_ext.bzl`, which symlinks this file into generated `@perfetto_cfg`.
- Risks: none visible beyond the file being a single export point.
- Study notes: this file matters only because Bazel repository rules need a targetable source path.
