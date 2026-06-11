# Research: sources/mold/third-party/tbb/.github/workflows/coverity.yml

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/.github/workflows/coverity.yml`
Push-only `master` workflow for Coverity Scan, additionally gated to the upstream repo name `uxlfoundation/oneTBB`. It downloads the Coverity tool with `COVERITY_TOKEN`, configures CMake with `-DTBB_CPF=ON`, builds via `cov-build`, archives `cov-int`, and submits results with `COVERITY_EMAIL`. Risk points are secret dependence, external `curl` downloads, and a fixed Linux/GCC build path that may not match all supported configurations.
