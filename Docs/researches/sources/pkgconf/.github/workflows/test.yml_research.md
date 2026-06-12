# Research: sources/pkgconf/.github/workflows/test.yml

## Purpose
`test.yml` is pkgconf’s main GitHub Actions CI workflow. It validates builds and tests across Windows MSVC, Windows MSYS2, Debian, Alpine, Meson, Autotools, Muon, static-lite builds, compiler analysis, and sanitizers.

## Important APIs/Data Structures
The workflow triggers on `push` and `pull_request`. Jobs include `msvc`, `msys2`, `debian-meson`, `debian-meson-asan`, `debian-autotools`, `alpine-meson`, `alpine-muon`, `alpine-autotools`, `analysis`, `llvm-sanitizers`, and `lite`. Matrices cover Windows x86, x64, and arm64 for MSVC, plus an MSYS2 MinGW target.

## Control Flow
Each job checks out code, installs platform-specific dependencies, configures a build system, compiles, and usually runs tests. Meson jobs run `meson test`; autotools jobs run `make distcheck`; Muon runs `muon test`; the lite job builds and checks `Makefile.lite` with explicit `PKG_DEFAULT_PATH`, `SYSTEM_LIBDIR`, and `SYSTEM_INCLUDEDIR`.

## Dependencies
The workflow depends on GitHub-hosted runners and container images, `actions/checkout`, MSVC setup, Python/Meson/Ninja, WiX for MSI builds, MSYS2 packages, Debian/Alpine package managers, autotools/libtool, Muon/Samurai, Clang sanitizers, Kyua/ATF, and the project test runner.

## Integration Points
It exercises both `Makefile.am`/autotools and `Makefile.lite` from this work item, plus Meson files not in the listed set. It also validates Windows MSI generation in CI, overlapping with release workflow behavior.

## Risks
The workflow is broad and sensitive to runner image/package changes. Sanitizer jobs can expose toolchain-specific behavior. The lite build writes `libpkgconf/config.h` in-tree, so CI cleanup/isolation matters. Windows artifact upload captures build products but does not by itself validate installer installation.

## Test/Build Signals
Signals are successful compile/test completion for each job family: MSVC/MSYS2 Windows tests, Debian/Alpine Meson tests, autotools `distcheck`, analyzer build with `-fanalyzer`, Clang address/undefined sanitizer tests, and `Makefile.lite check`.
