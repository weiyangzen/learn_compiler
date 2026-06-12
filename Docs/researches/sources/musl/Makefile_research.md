# Research: sources/musl/Makefile

## Purpose
This GNU Make build script drives musl libc compilation, header generation, archive/shared-library creation, wrapper tool generation, installation, distribution archives, and cleanup. It is intentionally centralized: `config.mak` and `arch/$(ARCH)/arch.mak` provide local overrides while this file defines the common build graph.

## Important APIs/Data Structures
- Configuration variables include `srcdir`, `exec_prefix`, `bindir`, `prefix`, `includedir`, `libdir`, `syslibdir`, `MALLOC_DIR`, `SRC_DIRS`, `BASE_GLOBS`, `ARCH_GLOBS`, `BASE_SRCS`, `ARCH_SRCS`, `BASE_OBJS`, `ARCH_OBJS`, `REPLACED_OBJS`, `ALL_OBJS`, `LIBC_OBJS`, `LDSO_OBJS`, `CRT_OBJS`, `AOBJS`, `LOBJS`, `GENH`, `GENH_INT` and more.
- Main object sets: `BASE_SRCS`, `ARCH_SRCS`, `ALL_OBJS`, `LIBC_OBJS`, `LDSO_OBJS`, `CRT_OBJS`, `AOBJS`, and `LOBJS`.
- Generated headers: `obj/include/bits/alltypes.h`, `obj/include/bits/syscall.h`, and `obj/src/internal/version.h`.
- Build outputs: `lib/libc.a`, `lib/libc.so`, CRT objects in `lib/`, empty compatibility archives, `lib/musl-gcc.specs`, and `obj/musl-gcc`.
- Targets/rules include `all`, `all`, `$(ALL_LIBS) $(ALL_TOOLS) $(ALL_OBJS) $(ALL_OBJS`, `$(OBJ_DIRS)`, `obj/include/bits/alltypes.h`, `obj/include/bits/syscall.h`, `obj/src/internal/version.h`, `obj/src/internal/version.o obj/src/internal/version.lo`, `obj/crt/rcrt1.o obj/ldso/dlstart.lo obj/ldso/dynlink.lo`, `obj/crt/crt1.o obj/crt/Scrt1.o obj/crt/rcrt1.o obj/ldso/dlstart.lo`, `obj/crt/rcrt1.o`, `obj/crt/Scrt1.o obj/crt/rcrt1.o`, `$(OPTIMIZE_SRCS`, `$(MEMOPS_OBJS) $(MEMOPS_OBJS`, `$(NOSSP_OBJS) $(NOSSP_OBJS`, `$(CRT_OBJS)`, `$(LOBJS) $(LDSO_OBJS)`, `obj/%.o`, `obj/%.o`, `obj/%.o`, `obj/%.lo`, `obj/%.lo` and more.

## Control Flow
The Makefile first derives source, object, include, library, and tool lists from `srcdir`, `ARCH`, and optional compatibility settings. It includes `config.mak` and the active architecture makefile. If `ARCH` is empty, `all` prints a configuration error and exits. Otherwise `all` builds libraries and wrapper tools, creates needed object directories as order-only prerequisites, generates bits headers, compiles `.c`, `.s`, and `.S` sources into normal and PIC objects, links `libc.so`, archives `libc.a`, creates empty legacy libraries, and installs headers/libs/tools through `tools/install.sh`.

## Dependencies
The file requires GNU make, a configured `ARCH`, a working C compiler/assembler through `CC`, binutils-style `ar` and `ranlib`, sed/awk/cp/printf/rm/mkdir/chmod shell tools, `tools/mkalltypes.sed`, `tools/version.sh`, `tools/musl-gcc.specs.sh`, architecture headers under `arch/$(ARCH)`, and optional `config.mak` overrides.

## Integration Points
This is the top-level integration point between musl source layout, architecture ports, generated public headers, libc objects, dynamic linker objects, CRT startup objects, install layout, and wrapper compiler scripts. Architecture files in this work item are selected by the `-I$(srcdir)/arch/$(ARCH) -I$(srcdir)/arch/generic` include order and by `ARCH_GLOBS` source discovery.

## Risks
The build graph is sensitive to include ordering, object replacement between generic and architecture-specific sources, PIC vs non-PIC object selection, stack-protector suppression for startup/TLS code, and generated header freshness. Incorrect `ARCH`, `SUBARCH`, `syslibdir`, or `LDSO_PATHNAME` values can produce binaries that compile but fail at runtime or install an unusable dynamic loader symlink.

## Test/Build Signals
Build signal: `make ARCH=<target>` should produce `lib/libc.a`, `lib/libc.so`, CRT objects, and `obj/musl-gcc`. Install signal: `make install DESTDIR=<staging>` should populate headers, libraries, tools, and the dynamic-loader link. Cleanup signal: `make clean` removes `obj` and `lib`; `make distclean` also removes `config.mak`.
