# Research: sources/valgrind/dhat/Makefile.am

## Purpose
This Automake file defines how the DHAT Valgrind tool and its preload shared object are built and installed for primary and optional secondary platforms. It also installs DHAT headers and viewer assets.

## Important APIs/Data Structures
- Includes `$(top_srcdir)/Makefile.tool.am` for common Valgrind tool build rules.
- `EXTRA_DIST` ships documentation and viewer files: `docs/dh-manual.xml`, `dh_view.html`, `dh_view.css`, and `dh_view.js`.
- `pkginclude_HEADERS` installs `dhat.h`.
- `dhat_DATA` installs viewer assets under `$(pkglibexecdir)` via `dhatdir`.
- `noinst_PROGRAMS` builds `dhat-@VGCONF_ARCH_PRI@-@VGCONF_OS@` and optionally `dhat-@VGCONF_ARCH_SEC@-@VGCONF_OS@`.
- `DHAT_SOURCES_COMMON` is `dh_main.c`.
- `VGPRELOAD_DHAT_SOURCES_COMMON` is `dh_replace_strmem.c`.
- Per-platform Automake variables set `SOURCES`, `CPPFLAGS`, `CFLAGS`, `DEPENDENCIES`, `LDADD`, `LDFLAGS`, and custom `LINK` commands.

## Control Flow
Automake expands the primary-platform rules unconditionally and the secondary-platform rules under `VGCONF_HAVE_PLATFORM_SEC`. Tool executables link through `coregrind/link_tool_exe_@VGCONF_OS@` with configured load addresses. Preload shared objects are built with platform-specific preload C flags and replacement-malloc dependencies. Darwin builds also list `noinst_DSYMS` for generated debug symbol bundles.

## Dependencies
The file depends on Valgrind's configure substitutions such as `VGCONF_ARCH_PRI`, `VGCONF_OS`, platform caps variables, `VALT_LOAD_ADDRESS_PRI/SEC`, `LTO_CFLAGS`, `TOOL_DEPENDENCIES_*`, `TOOL_LDADD_*`, `PRELOAD_LDFLAGS_*`, and `LIBREPLACEMALLOC_*`. Source dependencies are `dh_main.c`, `dh_replace_strmem.c`, `dhat.h`, and viewer assets.

## Integration Points
This build file integrates DHAT with the top-level Valgrind tool build system, coregrind linker wrappers, replacement malloc infrastructure, preload shared-object conventions, installation of public headers, and installation of the browser-based DHAT viewer.

## Risks
Automake variable names embed configured architecture/OS substitutions, so spelling must exactly match generated names. Preload code runs on the simulated CPU and must be built with `AM_CFLAGS_PSO_*`, not normal tool flags. Viewer installation path is compiled into DHAT via `-DDHAT_VIEW_DIR=\"$(dhatdir)\"`, so build/install path mismatches can break report viewing.

## Test/Build Signals
Build signals include successful primary and secondary DHAT executable builds, preload `.so` builds, Darwin dSYM generation, and install tree containing `dhat.h` plus viewer files. Runtime signals include DHAT launching, replacement string/memory preload behavior, and DHAT locating `dh_view.html`, `dh_view.css`, and `dh_view.js` through `DHAT_VIEW_DIR`.
