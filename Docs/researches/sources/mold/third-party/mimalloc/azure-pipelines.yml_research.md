# Research: sources/mold/third-party/mimalloc/azure-pipelines.yml

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/azure-pipelines.yml`
Azure Pipelines CI matrix for Windows, Ubuntu, and macOS across debug/release/secure and multiple compiler/sanitizer combinations. Important configuration is the per-job `cmakeExtraArgs`, environment compiler selection, `ctest` execution, and extra guarded-mode env var on Ubuntu. Integration role is validating the CMake configuration across supported platforms and build modes. Risk is maintenance burden: the matrix encodes supported combinations explicitly, so new options/platform changes require synchronized CI edits.
