# Research: sources/mold/.github/workflows/build-all.yml

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/build-all.yml`
- Purpose: scheduled/manual GitHub Actions workflow to build release tarballs across Linux architectures plus Windows, but only when main has changed since the last successful run.
- Important symbols/config: `check-changes` job uses `gh run list` and `gh api`; Linux matrix covers `x86_64`, `aarch64`, `arm`, `riscv64`, `ppc64le`, `s390x`, `loongarch64`; Windows uses `cmake -T clangcl`.
- Dependencies/integration: calls repo script `./dist.sh`, uploads `dist/mold-*`; relies on Podman, QEMU, GHCR login, GitHub CLI, `jq`.
- Risks/study notes: change detection is workflow-history based rather than source-tree diff based; Windows artifact naming depends on `TAG`, which is not defined in this workflow, so filename expansion may yield an empty version.
