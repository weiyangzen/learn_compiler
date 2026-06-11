# Research: sources/mold/third-party/zstd/.github/workflows/windows-artifacts.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/windows-artifacts.yml`
- **Purpose / configuration:** Builds Windows release ZIPs for `mingw64` and `mingw32`, statically linking a separately cloned zlib `v1.2.11`. Uses `build_package.bat`, renames `bin/` into tagged artifact directories, zips with `7z`, and uploads artifacts.
- **Integration / risks / notes:** Produces Windows-distributable binaries rather than source archives; ABI/tooling relevance is strong because it bakes in static zlib and MinGW toolchains. Risks: external `git clone` of an old fixed zlib version, and packaging correctness depends on batch script behavior not shown here.
