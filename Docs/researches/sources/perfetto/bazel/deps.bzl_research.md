# Research: sources/perfetto/bazel/deps.bzl

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/deps.bzl`
- Purpose: WORKSPACE-era dependency bootstrap for embedders not using bzlmod.
- Important configuration: `perfetto_deps()` conditionally registers external repos via `_add_repo_if_not_existing`; comments explicitly require sync with `tools/install-build-deps` and `bazel/perfetto_deps.bzl`.
- Dependencies: pulls protobuf 31.1, hermetic sqlite/sqlite_src archives, linenoise, expat, zlib, LLVM demangle snapshot, bazel_skylib, OpenCSD, RE2, and Abseil.
- Integration role: gives external consumers one function to populate third-party repos expected by Perfetto BUILD files.
- Risks: the TODO is significant: WORKSPACE embedders are described as currently broken because `bazel/rules.bzl` unconditionally loads `@rules_android`. This file does not solve that transitive dependency chain.
- Study notes: compare with `MODULE.bazel` and `perfetto_deps.bzl`; this file includes more bootstrapping for protobuf/abseil/re2 because bzlmod handles those elsewhere.
