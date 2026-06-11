# Research: sources/mold/third-party/zstd/.github/dependabot.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/dependabot.yml`
- **Purpose / configuration:** Enables weekly Dependabot updates for the `github-actions` ecosystem from repository root.
- **Integration / risks / notes:** Keeps pinned workflow actions current, which matters because CI logic here depends heavily on third-party actions. Scope is intentionally minimal; it does not manage package-manager dependencies or containers.
