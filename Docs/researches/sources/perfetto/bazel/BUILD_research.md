# Research: sources/perfetto/bazel/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/bazel/BUILD`
- Purpose: small Bazel support file exporting a test shell script and defining reusable platform/config selectors.
- Important symbols/configuration: `config_setting`s for macOS, Linux, FreeBSD, Windows, and arm64 CPU; Android `platform(...)` definitions for `arm64-v8a` and `x86_64`.
- Dependencies: relies on `@platforms//...` constraints; exported `run_ait_with_adb.sh` is consumed privately by a custom rule in `run_ait_with_adb.bzl`.
- Integration role: provides low-level selection primitives used by `select()` logic in macros like `default_cc_args()` from `rules.bzl`.
- Risks: `os_windows` explicitly notes it does not imply MSVC, so consumers must not over-assume toolchain semantics.
- Study notes: this file is infrastructure glue; its impact is disproportionate because many macros branch on these config labels.
