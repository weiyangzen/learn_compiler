# Research: sources/mold/.github/workflows/build-native.yml

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/build-native.yml`
- Purpose: simpler push/manual workflow building native tarballs for `x86_64`, `aarch64`, and `arm`.
- Important symbols/config: matrix over three targets; Linux-only; uploads tarball artifacts with compression disabled.
- Dependencies/integration: uses `./dist.sh`, Podman, GHCR login.
- Risks/study notes: no test-only fast path; always builds full distribution artifacts on every push.
