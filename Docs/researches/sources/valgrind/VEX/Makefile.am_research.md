# Research: sources/valgrind/VEX/Makefile.am

## Purpose
`VEX/Makefile.am` builds Valgrind's VEX translation library and installs VEX public headers. It also generates `pub/libvex_guest_offsets.h`, defines private/public header sets, and builds single-architecture plus multiarchitecture static libraries for primary and optional secondary platforms.

## Important APIs/Data Structures
- `pkginclude_HEADERS` lists public VEX headers such as `libvex.h`, guest-state headers, IR headers, and `libvex_inner.h`.
- `noinst_HEADERS` lists private VEX implementation headers including guest and host backend definitions.
- `BUILT_SOURCES` and `CLEANFILES` track `pub/libvex_guest_offsets.h`.
- `CFLAGS_FOR_GENOFFSETS` handles Clang's `-no-integrated-as` requirement.
- `pkglib_LIBRARIES` builds `libvex-<arch>-<os>.a` and `libvexmultiarch-<arch>-<os>.a` for primary and secondary platforms.
- `LIBVEX_SOURCES_COMMON` lists guest translators/helpers, host selectors/defs, IR machinery, register allocators, and embedded objdump support.
- `LIBVEX_CFLAGS_NO_LTO` and `LIBVEX_CFLAGS` configure VEX-specific aliasing and LTO behavior.

## Control Flow
The generated offsets rule compiles `auxprogs/genoffsets.c` to assembly, greps lines containing `xyzzy` and `#define`, normalizes target-specific assembly syntax with `sed`, writes `pub/libvex_guest_offsets.h`, and removes the temporary assembly file. Library targets then compile common VEX sources with platform-specific CPP/C flags and `-I$(srcdir)/priv`. Automake conditionals duplicate library definitions for secondary platform builds.

## Dependencies
It includes `Makefile.all.am`, depends on public guest-state headers for offset generation, uses configured `CC`, `CFLAGS`, `LTO_AR`, `LTO_RANLIB`, and platform substitutions, and relies on shell tools `rm`, `grep`, and `sed`. The source list depends on the private VEX implementation files named in this makefile.

## Integration Points
Coregrind and tools link against the produced `libvex` archives through `Makefile.tool.am`. Installed headers expose VEX interfaces to Valgrind internals and any consumers of the installed development files. `pub/libvex_guest_offsets.h` is consumed by assembly or low-level code that needs guest-state offsets.

## Risks
- Offset generation depends on compiler assembly output containing recognizable `#define` lines; compiler syntax changes can silently break or empty the generated header.
- Source list changes affect every architecture because the common list includes all guest and host backends.
- `libvex_inner.h` is installed but documented as not for end users, creating an API-stability risk.
- LTO tool substitutions must match the configured compiler; wrong `AR`/`RANLIB` can create unusable archives.

## Test/Build Signals
Signals are successful generation of `pub/libvex_guest_offsets.h`, successful archive builds for primary and secondary platforms, and downstream linking of coregrind/tools. Regression signals include VEX translation tests, Valgrind `make check`, and cross-builds where `genoffsets.c` is compiled but not executed.
