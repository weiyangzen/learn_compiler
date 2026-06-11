# Research: sources/perfetto/MODULE.bazel

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/MODULE.bazel`
- Purpose: bzlmod entrypoint for Perfetto’s Bazel build. It declares direct module deps, Android SDK/NDK toolchains, Perfetto-specific repository extensions, and Maven artifacts for Android tests.
- Important configuration: module name/version are minimal (`perfetto`, `0.0.0`). Abseil uses both `bazel_dep` and `git_override`, pinning an exact commit; Android SDK is configured for API 35 / build-tools `35.0.1`, NDK for API 26.
- Dependencies: `abseil-cpp`, `re2`, `bazel_skylib`, `platforms`, `protobuf`, `rules_python`, `rules_android`, `rules_jvm_external`, `rules_android_ndk`, plus local extensions `//bazel:perfetto_cfg_ext.bzl` and `//bazel:perfetto_deps.bzl`.
- Integration role: establishes hermetic external inputs for standalone Bazel builds and creates repos consumed later as `@perfetto_cfg`, `@androidsdk`, `@androidndk`, and `@perfetto_maven`.
- Risks: version skew is possible because some deps are mirrored in `bazel/deps.bzl`; comments indicate Android tooling assumes environment variables populated by project scripts. The hardcoded SDK/NDK API levels are important compatibility constraints.
- Study notes: this file is the Bazel analogue of top-level dependency bootstrapping, while actual target macros live in `bazel/rules.bzl`.
