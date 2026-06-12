# Research: sources/pahole/CMakeLists.txt

## Purpose
This CMake file defines the pahole/dwarves build: dependency discovery, optional embedded libbpf build, library targets, executable targets, installation layout, version definitions, and build flags.

## Important APIs/data structures
Important CMake options and variables include `LIBBPF_EMBEDDED`, `LIBBPF_FOUND`, `BUILD_SHARED_LIBS`, `GIT_SUBMODULE`, `CMAKE_BUILD_TYPE`, `CMAKE_C_FLAGS_*`, `DWARVES_MAJOR_VERSION`, and `DWARVES_MINOR_VERSION`. Targets include object library `bpf`, libraries `dwarves`, `dwarves_emit`, `dwarves_reorganize`, and executables `codiff`, `ctracer`, `dtagnames`, `pahole`, `pdwtags`, `pglobal`, `pfunct`, `prefcnt`, `scncopy`, and `syscse`.

## Control flow
CMake first configures embedded versus system libbpf. It sets include paths, module search paths, default build type, warning/optimization flags, shared-library default, version defines, and required packages. If embedded libbpf is enabled in a git checkout, it can update submodules. It checks for `reallocarray` and adds a compatibility define when needed. It builds libbpf objects if no system libbpf is found, assembles core library source lists, creates libraries and executables, links dependencies, then installs binaries, libraries, headers, man page, optional Python runtime files, and runtime support files.

## Dependencies
Required packages are DWARF, ZLIB, argp, obstack, and optionally Python3. System libbpf is found through pkg-config when `LIBBPF_EMBEDDED` is off. Embedded libbpf depends on submodule contents under `lib/bpf`.

## Integration points
GitHub scripts call this file with `-DGIT_SUBMODULE=OFF` and sometimes `-DBUILD_SHARED_LIBS=OFF`. Installed tools and libraries are consumed by kernel build/selftest scripts. Headers and runtime files define the public installation surface.

## Risks
Default Debug flags include `-Werror`, which can break builds on newer compilers. Automatic submodule updates during configure can surprise packagers unless disabled. `LIB_INSTALL_DIR` is used in install commands but `GNUInstallDirs` usually provides `CMAKE_INSTALL_LIBDIR`; this may rely on compatibility or external definition. Missing embedded libbpf files are fatal.

## Test/build signals
Strong signals are successful configure with embedded and system libbpf, static and shared builds, full target compilation, install into a staged prefix, and CI workflows that run `pahole`, `pfunct`, kernel builds, and selftests.
