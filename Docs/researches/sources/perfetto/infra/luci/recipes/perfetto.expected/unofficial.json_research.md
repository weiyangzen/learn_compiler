# Research: sources/perfetto/infra/luci/recipes/perfetto.expected/unofficial.json

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/luci/recipes/perfetto.expected/unofficial.json`
Purpose: expectation snapshot for a non-official Linux build. It verifies that unofficial builders compile all Linux targets but do not publish artifacts.

Important symbols/configuration: branch fetch from `refs/heads/main`; `build-deps --linux-arm`; platform groups for `linux-amd64`, `linux-arm`, `linux-arm64`; each group runs `gn gen`, `gn clean`, `ninja` with the six main targets.

Dependencies: git, `tools/install-build-deps`, `tools/gn`, and `tools/ninja`. No `gsutil`, `cipd`, or SDK steps appear.

Integration role: exercises the early return in `BuildForPlatform()` when builder name does not include `official`, and skips the Linux `SDK upload` stage for non-official builders.

Risks: easy to accidentally regress by widening upload conditions or changing builder-name matching. The fixture is also sensitive to target-list changes across all Linux platforms.

Study notes: this file is useful to isolate “build-only” behavior from release/publishing behavior in `perfetto.py`.
