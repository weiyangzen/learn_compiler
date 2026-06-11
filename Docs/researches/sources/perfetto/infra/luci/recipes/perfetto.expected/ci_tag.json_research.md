# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/ci_tag.json

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/ci_tag.json`
Purpose: expectation snapshot for an official tagged Linux release build. It captures release-specific publishing behavior that differs from ordinary branch builds.

Important symbols/configuration: fetches `refs/tags/upstream/v50.1`; builds `linux-amd64`, `linux-arm`, and `linux-arm64`; `build-deps` adds `--linux-arm`; GCS uploads go to three prefixes per artifact: `v50.1/...`, `latest/...`, and `latest-tagged/...`; CIPD registration adds both refs `latest` and `latest-tagged` and tags `git_revision:` plus `git_tag:v50.1`; SDK upload stage generates and zips both C and C++ amalgamated SDKs.

Dependencies: same recipe toolchain as Linux branch builds plus `archive` for zipping SDK outputs and `tools/gen_amalgamated` for SDK generation.

Integration role: tests the tagged-release branch of `RunSteps()`, especially propagation of `maybe_git_tag` into GCS paths, CIPD refs/tags, and SDK uploads.

Risks: release semantics are encoded in many repeated expected commands; adding/removing artifacts or changing tag naming ripples through hundreds of lines. The SDK stage is also tied to exact filenames `perfetto.h/.cc` and `perfetto_c.h/.cc`.

Study notes: this file is the clearest map of release publication policy: binaries for three Linux targets, plus tagged SDK archives, all mirrored into versioned and rolling locations.
