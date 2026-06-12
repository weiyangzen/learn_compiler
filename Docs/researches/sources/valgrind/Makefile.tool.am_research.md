# Research: sources/valgrind/Makefile.tool.am

## Purpose
`Makefile.tool.am` is the shared Automake fragment for building a Valgrind tool and its tests. It defines core/VEX dependencies, static tool link flags, replacement-malloc preload archive inputs, and common local install/in-place hooks.

## Important APIs/Data Structures
- `SUBDIRS = . tests` makes each tool build its own directory and then its tests.
- `TOOL_DEPENDENCIES_<PLATFORM>` names the platform-specific coregrind and VEX static libraries a tool links against.
- `TOOL_LDADD_<PLATFORM>` combines dependencies, `-lgcc`, and, for many builds, `libgcc-sup`.
- `TOOL_LDFLAGS_<PLATFORM>` defines static, no-default-lib, no-start-files linking and platform-specific entry/start-symbol behavior.
- `LIBREPLACEMALLOC_<PLATFORM>` and `LIBREPLACEMALLOC_LDFLAGS_<PLATFORM>` select the replacement malloc preload archive, often wrapped in `--whole-archive`.
- Local targets delegate to shared `inplace`, install, uninstall, and dSYM rules from `Makefile.all.am`.

## Control Flow
Configure-time conditionals create primary and optional secondary platform dependency/link variables. Compiler conditionals control whether `libgcc-sup` is added, with a special Clang/ARM64 Linux case. OS and architecture variables choose tool LDFLAGS, including MIPS/nanoMIPS `__start`, nanoMIPS `-Wl,-no-relax`, and Android ARM `-z noexecstack`. The standard Automake hooks run in-place symlinking, installation, uninstallation, and cleaning.

## Dependencies
It depends on `Makefile.all.am`, coregrind static libraries, VEX static libraries, platform-specific `libgcc-sup` and `libreplacemalloc_toolpreload` archives, configured compiler/linker flags, and linker support for the low-level options used per platform.

## Integration Points
Every Valgrind tool makefile can include this fragment and then define its own program sources. The fragment is the bridge between a tool frontend and the shared Valgrind runtime, VEX translator, and replacement malloc preloads.

## Risks
- Static linking with custom entry points is fragile across linkers; `@FLAG_NO_BUILD_ID@`, `-Ttext` compatibility, and start-symbol names are platform-sensitive.
- Missing a platform entry for a new architecture breaks all tools even if coregrind and VEX build.
- `LIBREPLACEMALLOC_LDFLAGS_*` must match available coregrind archive names exactly.
- Clang-specific `libgcc-sup` behavior is conditional and architecture-specific, so tool link failures may differ by compiler.

## Test/Build Signals
Signals include successful builds of each tool executable, successful `.in_place` symlink creation, `make install`/`make uninstall` of tool executables and dSYM bundles, and tool test execution through each tool's `tests` subdirectory. New platforms should validate link maps and startup by running at least the `none` tool.
