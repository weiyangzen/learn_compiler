# Research: sources/lttng-modules/scripts/maintainer/do-release.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/maintainer/do-release.sh`
Purpose: maintainer-only release packaging workflow for tagged versions. Important logic: validates args, source/output dirs, and tag existence; archives `v${REL}` with `git archive`, compresses to `.tar.bz2`, writes `md5`/`sha256`, and optionally GPG-signs. Dependencies/integration: depends on Git tags, `bzip2`, checksum tools, and GPG; uses repository attributes from the release tag. Risks/study notes: assumes maintainer environment and default key setup; no dry-run mode and no guard against overwriting existing artifacts.
