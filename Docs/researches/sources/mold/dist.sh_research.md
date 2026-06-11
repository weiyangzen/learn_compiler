# Research: sources/mold/dist.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/dist.sh`
- Purpose: reproducible release-packaging script that builds `mold-$version-$arch-linux.tar.gz` inside pinned Podman images, optionally cross-architecture under QEMU.
- Important symbols/config: architecture dispatch, per-arch container recipes pinned to old Debian or distro snapshots, `SOURCE_DATE_EPOCH` from git commit time, two-stage build (`cmake`, install, rebuild with `MOLD_USE_MOLD=1`), deterministic tarball creation.
- Dependencies/integration: reads version from `CMakeLists.txt`, clones bare `.git` if missing, uses Podman, Git, CMake, Clang, and archive toolchains built or installed in-container.
- Risks/study notes: reproducibility and supply-chain hardening drive most design choices; script is sensitive to remote archive availability and snapshot URLs; `setarch linux32` is used to avoid wrong `uname -m` inside ARM32 container.
