# Research: sources/perfetto/bazel/standalone/perfetto_cfg.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/standalone/perfetto_cfg.bzl`
- Purpose: standalone definition of the `PERFETTO_CONFIG` struct that parameterizes the Bazel macro layer.
- Important symbols/configuration: `root = "//"`, third-party dep label mappings, per-dependency copts, visibility policy, `rule_overrides`, and default `-std=c++17` in `default_cxxopts`. Java proto is explicitly `_noop_override`; skill rules default to `None`.
- Dependencies: points at local build-config/version/platform targets and external repos like `@perfetto_dep_zlib`, `@re2`, `@com_google_protobuf`, `@perfetto_maven`.
- Integration role: all `perfetto_*` macros in `rules.bzl` consult this struct to resolve labels and choose override behavior. It is the main portability seam between standalone Bazel and alternate embedding environments.
- Risks: comments explicitly document override expectations; if embedders do not supply compatible targets, failures will be broad because many wrappers depend on this struct. The typo “invidivual” is harmless, but the semantics around `None` vs `_noop_override` matter.
- Study notes: this file is effectively the contract for Bazel embedding. Read it before reading BUILD targets.
