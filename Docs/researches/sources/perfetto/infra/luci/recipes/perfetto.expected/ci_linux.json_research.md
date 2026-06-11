# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/ci_linux.json

Source group: `group-007468-3d94f3095025`
Grouped report: `Docs/researches/groups/group-007468-3d94f3095025_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_linux.json`
Purpose: golden expectation for the Linux CI recipe flow. It covers multi-arch Linux builds plus a post-build SDK packaging/upload phase.

Important symbols/configuration:
- Source checkout prelude matches Android: ensure dir, `git init/fetch/checkout/rev-parse`.
- Dependency bootstrap differs: `python3 tools/install-build-deps --linux-arm`, implying the Linux bot prepares for cross-arch output, not just host `amd64`.
- Three Linux variants are encoded: `linux-amd64`, `linux-arm`, `linux-arm64`.
- GN args stay uniform except `target_cpu` and `target_os="linux"`:
  - `is_clang=true`
  - `monolithic_binaries=true`
  - `is_debug=false`
  - `enable_perfetto_etm_importer=false`
- Ninja target set matches Android: `trace_processor_shell`, `traceconv`, `tracebox`, `perfetto`, `traced`, `traced_probes`.
- Each binary is uploaded to GCS twice and published to a distinct CIPD package, mirroring the Android matrix.
- Extra `SDK upload` phase:
  - ensures `[CLEANUP]/sdk`
  - runs `python3 .../tools/gen_amalgamated --sdk all --output [CLEANUP]/sdk/perfetto`
  - archives `perfetto.h` + `perfetto.cc` into `perfetto-cpp-sdk-src.zip`
  - archives `perfetto_c.h` + `perfetto_c.cc` into `perfetto-c-sdk-src.zip`
  - uploads both zips to versioned and `latest/sdk/` GCS paths

Dependencies/integration role:
- Same recipe/infra dependencies as Android, plus `recipe_engine::archive` for zip creation.
- This golden defines both binary release behavior and SDK-source export behavior for Linux CI.

Risks:
- Same brittleness as other expectation files: command text, nesting, artifact names, and output paths are test-significant.
- SDK packaging depends on exact filenames from `tools/gen_amalgamated`; any change in generated file layout would require golden updates.
- No visible signing/checksum publication beyond CIPD’s `sha256` build hash selection.
- Only Linux includes SDK upload here, so recipe divergence across platforms is intentional and must be maintained carefully.

Study notes:
- This file is the clearest visible source for Perfetto’s Linux artifact matrix and SDK release pipeline.
- The `archive.py` `stdin` payloads are especially useful because they show the precise contents expected in the exported SDK zips.
