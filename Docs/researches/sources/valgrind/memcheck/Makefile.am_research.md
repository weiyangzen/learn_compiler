# Research: sources/valgrind/memcheck/Makefile.am

## Purpose
This Automake file builds the Memcheck Valgrind tool executables and preload shared objects for primary and optional secondary platforms.

## Important APIs and Data Structures
- `pkginclude_HEADERS` installs public `memcheck.h`; `noinst_HEADERS` keeps `mc_include.h` private.
- `MEMCHECK_SOURCES_COMMON` lists the core tool sources: leak checker, malloc wrappers, main, assembly support, translator, machine support, and error handling.
- `VGPRELOAD_MEMCHECK_SOURCES_COMMON` lists `mc_replace_strmem.c`, the preload replacement code for client-side string/memory functions.
- Per-platform targets are generated with `@VGCONF_ARCH_PRI@`, `@VGCONF_ARCH_SEC@`, and `@VGCONF_OS@`.

## Control Flow
- Includes `Makefile.tool.am`.
- Declares `memcheck-<arch>-<os>` as a non-installed program for the primary platform and optionally for the secondary platform.
- Assigns platform-specific CPPFLAGS, CFLAGS, dependencies, LDADD, LDFLAGS, and custom link commands using `coregrind/link_tool_exe_<os>`.
- Builds `vgpreload_memcheck-<arch>-<os>.so` preload objects for primary and optional secondary platforms.
- On Darwin, records dSYM bundles for non-installed programs.

## Dependencies
- Depends on top-level Valgrind build macros and configured platform variables.
- Tool executables depend on `TOOL_DEPENDENCIES_*` and `TOOL_LDADD_*`.
- Preload shared objects depend on `LIBREPLACEMALLOC_*` and platform-specific preload linker flags.

## Integration Points
- Connects `mc_errors.c` and `mc_include.h` to the Memcheck build.
- Separates host-tool code from preload code that runs in the simulated/client environment.
- Supports dual-architecture builds through duplicated primary/secondary target stanzas.

## Risks
- Platform macro mismatches can create invalid Automake target names or miss a secondary build.
- The custom link command is part of Valgrind's low-level tool loading model; changing it can break runtime loading.
- Preload CFLAGS intentionally use `AM_CFLAGS_PSO_*`, not normal tool CFLAGS, because the preload object runs on the simulated CPU.

## Test/Build Signals
- A successful build produces `memcheck-<arch>-<os>` and `vgpreload_memcheck-<arch>-<os>.so` for enabled platforms.
- `make dist` should include the XML docs and private/public headers as declared.
