# Research: sources/mold/.github/workflows/run-msan.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/run-msan.sh`
- Purpose: builds a MemorySanitizer-capable container image, compiles instrumented libc++/libc++abi/libunwind, then builds/tests mold against that toolchain.
- Important symbols/config: distinguishes local image vs GHCR-cached image; configures mold with `-DMOLD_USE_MSAN=ON`, `-DMOLD_STDLIB_PREFIX=/msan`, `-DMOLD_USE_MIMALLOC=0`, `-DMOLD_USE_SYSTEM_TBB=1`, `-DMOLD_USE_MOLD=1`.
- Dependencies/integration: Podman-based; depends on Clang/LLVM 20 in container and source build of LLVM 21 runtimes.
- Risks/study notes: expensive and network-heavy; mounts repo read-only into container, so all build artifacts stay ephemeral inside container FS.
