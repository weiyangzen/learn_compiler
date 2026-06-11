# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/ci_mac.json

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_mac.json`
Purpose: LUCI recipe expectation snapshot for the official mac CI builder. It records the exact nested steps, commands, and annotations the recipe test expects when building and publishing mac artifacts.

Important symbols/configuration: two platform subtrees, `mac-amd64` and `mac-arm64`; mac toolchain install via CIPD package `infra/tools/mac_toolchain/${platform}` pinned to `git_revision:e9b1fe29...`; Xcode install/select/reset steps; GN args include `is_clang=true monolithic_binaries=true is_debug=false enable_perfetto_etm_importer=false target_os="mac"` with `target_cpu` set to `x64` or `arm64`; build targets are `trace_processor_shell`, `traceconv`, `tracebox`, `perfetto`, `traced`, `traced_probes`.

Dependencies: git checkout, `tools/install-build-deps`, `tools/gn`, `tools/ninja`, `macos_sdk` support, `gsutil` uploads, and CIPD package build/register flows.

Integration role: this fixture validates `GenTests(api)` + `RunSteps()` output for the mac official builder, including artifact publication to GCS and CIPD. It is the regression oracle for recipe behavior on mac.

Risks: highly brittle to any step rename, ref/path normalization, toolchain pin update, artifact list change, or nesting change. The snapshot also encodes upload layout and package naming, so even small release-process changes require fixture refresh.

Study notes: unlike Windows, uploads come from `out/<platform>/stripped`; each artifact is uploaded both to a revision directory and `latest`, then registered in CIPD under `perfetto/<artifact>/<platform>`.
