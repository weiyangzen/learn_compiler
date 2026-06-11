# Research: sources/perfetto/bazel/perfetto_cfg_ext.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/perfetto_cfg_ext.bzl`
- Purpose: bzlmod extension that synthesizes a `@perfetto_cfg` repo exposing `PERFETTO_CONFIG`.
- Important symbols: `_perfetto_cfg_repository_impl`, repository rule `_perfetto_cfg_repository`, module extension `perfetto_cfg_ext`.
- Dependencies: symlinks `@perfetto//bazel/standalone:perfetto_cfg.bzl` into the generated repo and writes a tiny `BUILD.bazel` exporting it.
- Integration role: normalizes config lookup to `@perfetto_cfg//:perfetto_cfg.bzl`, letting Bazel files avoid hardcoding standalone vs embedded config locations.
- Risks: this extension assumes the standalone config file shape is valid for the consuming module. Any future split between standalone and embedded config would need changes here.
- Study notes: the key mechanism is repository synthesis by symlink, not value copying.
