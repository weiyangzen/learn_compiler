# Research: sources/lttng-tools/src/common/version-git.cpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/version-git.cpp`
- Purpose: trivial accessor returning the build-generated Git version string.
- Important symbols/configuration: `lttng::get_git_version() noexcept` returns `GIT_VERSION` from generated include `version-git.i`.
- Dependencies: generated build artifact `version-git.i` and corresponding declaration header.
- Integration role: isolates build-time version stamping behind a stable function.
- Risks: behavior depends entirely on generated include contents; if generation fails or lags, runtime version reporting will be wrong even though this source is simple.
- Study notes: useful as a marker that Git version injection is handled at build time, not computed dynamically.
