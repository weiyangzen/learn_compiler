# Research: sources/perfetto/infra/luci/recipes/perfetto.py

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.py`
Purpose: LUCI recipe that checks out Perfetto, installs build dependencies, builds per-platform artifacts, optionally uploads binaries/CIPD packages, and publishes SDK zip archives for official Linux/tagged builds.

Important symbols/configuration: `DEPS` pulls recipe modules for gsutil, archive, buildbucket, cipd, context, file/path/platform/step, and platform SDK helpers; `PROPERTIES['repository']` defaults to the Chromium mirror of the GitHub repo; `ARTIFACTS` defines published targets plus platform filters and one filename override for `heapprofd_glibc_preload`; `BuildContext` carries `src_dir`, `git_revision`, and optional tag; `GnArgs()` centralizes GN flags and cross-target mapping; `should_build_artifact()` gates per-platform artifact selection.

Dependencies: `tools/install-build-deps`, `tools/gn`, `tools/ninja`, `tools/gen_amalgamated`, GCS bucket `perfetto-luci-artifacts`, CIPD packaging/register APIs, Buildbucket input ref selection, and SDK wrappers `api.macos_sdk()` / `api.windows_sdk()`.

Integration role: this is the source-of-truth orchestrator for the expectation JSON files. `RunSteps()` decides checkout ref, dependency-install mode, platform matrix, and whether official/tagged publication paths run. `GenTests()` synthesizes test cases that emit the `.expected/*.json` snapshots.

Risks: official/unofficial behavior is keyed off substring matching on `api.buildbucket.builder_name`; that is convenient but fragile to builder renames. `GnArgs()` special-cases only `android/linux/mac`, so Windows depends on host-native defaults. Artifact publication logic fans out to GCS, PDB uploads, and CIPD, making changes high blast-radius. The fixture behavior also depends on Buildbucket’s populated ref string.

Study notes: the most important control points are `UploadArtifact()`, `UploadSDK()`, and `RunSteps()`. The `ARTIFACTS` table is effectively the ABI/public-delivery manifest for binaries and should be read first when tracing publication behavior.
