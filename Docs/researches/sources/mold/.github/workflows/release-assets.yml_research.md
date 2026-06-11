# Research: sources/mold/.github/workflows/release-assets.yml

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/release-assets.yml`
- Purpose: tag-triggered release pipeline that builds Linux and Windows artifacts and uploads them to a GitHub Release, creating a draft release if needed.
- Important symbols/config: trigger `tags: ['v[0-9]*']`; `TAG=${{ github.ref_name }}`; publish job uses `gh release view/create/upload --clobber`.
- Dependencies/integration: reuses `./dist.sh` and the Windows CMake packaging logic; merges downloaded artifacts into `dist/`.
- Risks/study notes: assumes GitHub CLI is available on runner; artifact naming between Linux and Windows must stay stable for release upload to be predictable.
