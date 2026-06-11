# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/ci_android.json

Source group: `group-007468-3d94f3095025`
Grouped report: `Docs/researches/groups/group-007468-3d94f3095025_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_android.json`
Purpose: recipe-engine expectation/golden for the Android CI recipe flow. It records the exact LUCI step graph, commands, contexts, nesting, and artifact publication behavior the recipe must emit.

Important symbols/configuration:
- Initial source sync shape is fixed: `git.ensure source dir`, `git init`, `git fetch --tags --force ... refs/heads/main`, `git checkout FETCH_HEAD`, `git rev-parse HEAD`.
- Dependency bootstrap is `python3 tools/install-build-deps --android`.
- Four Android build variants are covered: `android-arm`, `android-arm64`, `android-x86`, `android-x64`.
- Each variant runs:
  - `tools/gn gen` with `is_clang=true monolithic_binaries=true is_debug=false enable_perfetto_etm_importer=false target_os="android" target_cpu="..."`
  - `tools/gn clean`
  - `tools/ninja -C ...` for `trace_processor_shell`, `traceconv`, `tracebox`, `perfetto`, `traced`, `traced_probes`
- Each built binary is uploaded twice to GCS: versioned path `gs://perfetto-luci-artifacts//<arch>/...` and moving `latest/...`.
- Each binary is also packaged to CIPD with `pkg-build` and published with `pkg-register`, one package per binary/arch pair.

Dependencies/integration role:
- Uses recipe modules `recipe_engine::file` and `depot_tools::gsutil`, plus external `git`, `python3`, `cipd`.
- The embedded `luci_context`/`resultdb` blocks show this golden also validates infra metadata propagation, not just commands.
- Step annotations such as `@@@STEP_NEST_LEVEL@@@` and `@@@STEP_LINK@@@` make this ABI-like for recipe UI structure.

Risks:
- Very brittle by design: any rename, reorder, path-join change, or nesting change in the recipe will fail the expectation.
- Repeated GCS destinations contain double slashes after the bucket name, which suggests path concatenation quirks are part of the expected output.
- `pkg-register` uses `-tag git_revision:` with no visible revision suffix in this golden, so tag population likely depends on unseen recipe state.
- Coverage is packaging-oriented: it proves step emission and target selection, not correctness of produced binaries.

Study notes:
- This file is best read as the public contract of the Android CI recipe.
- The repeated per-arch/per-binary blocks make the naming scheme and publication matrix explicit without exposing the recipe source itself.
