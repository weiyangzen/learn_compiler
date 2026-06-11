# Research: sources/mold/.github/workflows/ci.yml

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/ci.yml`
- Purpose: main CI matrix for correctness and portability: ASan/TSan builds, MSan container build, multi-arch tests, distro containers, macOS, Windows, MSYS2, and FreeBSD.
- Important symbols/config: global `UBSAN_OPTIONS`; sanitizer toggles via CMake (`-DMOLD_USE_ASAN`, `-DMOLD_USE_TSAN`); cross-arch job installs extra toolchains; failures upload the build tree minus `CMakeFiles`.
- Dependencies/integration: invokes `install-build-deps.sh`, `install-cross-tools.sh`, `.github/workflows/install-extras.sh`, `.github/workflows/run-msan.sh`; uses `ctest`.
- Risks/study notes: coverage is broad but heterogeneous, so failures can come from toolchain packaging rather than mold code; macOS and Windows jobs build only, not test.
