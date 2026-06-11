# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/ci_win.json

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_win.json`
Purpose: expectation snapshot for the official Windows CI builder, covering checkout, Windows SDK setup, build, and artifact publication.

Important symbols/configuration: uses Windows path separators throughout; `build-deps` passes `--no-dev-tools`; Windows SDK is installed from CIPD package `chrome_internal/third_party/sdk/windows` at `uploaded:2024-01-11`; environment is populated from `SetEnv.x64.json` and injected into GN/Ninja via `VSINSTALLDIR` and `PATH`; GN args omit explicit `target_os/target_cpu`; build targets are only `trace_processor_shell`, `traceconv`, `perfetto`, `traced`.

Dependencies: git, `tools/install-build-deps`, `windows_sdk`, `tools/gn`, `tools/ninja`, `gsutil`, `cipd.bat`.

Integration role: validates the Windows-specific branch in `RunSteps()` and `BuildForPlatform()`, including lack of stripped binaries and `.pdb` sidecar uploads.

Risks: depends on exact Windows SDK package/version and JSON environment layout. Artifact expectations are platform-filtered; if `tracebox` or `traced_probes` ever become supported on Windows, both recipe logic and fixture must change.

Study notes: Windows publication differs materially from Unix targets: binaries come straight from `out/windows-amd64`, each uploaded artifact also gets `.pdb` uploads, and CIPD packages contain `.exe` files only.
