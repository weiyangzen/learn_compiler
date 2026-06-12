# Research: sources/yasm/tools/re2c/Makefile.inc

## Purpose
This automake fragment builds the embedded `re2c` program for the build host and lists its sources, docs, and examples for distribution.

## Important APIs/Data Structures
- `noinst_PROGRAMS += re2c` defines a non-installed helper executable.
- `re2c_LDADD` is manually assembled from build-host object names.
- `re2c_LINK = $(CCLD_FOR_BUILD) -o $@` and each object rule uses `$(CC_FOR_BUILD)`/`$(CFLAGS_FOR_BUILD)`.
- `EXTRA_DIST` enumerates source, generated bootstrap scanner, documentation, and examples.

## Control Flow
Automake compiles each source with the build compiler, then links `re2c` as a host tool even during cross-builds. Distribution rules package the helper's full source and sample files.

## Dependencies
It depends on build-system variables for host compilation and on the listed C/header files. Example and documentation files are distribution dependencies, not build inputs.

## Integration Points
This fragment is critical for cross-compilation because scanner generation must run on the build host, not the target. It mirrors `CMakeLists.txt` but with more explicit host-tool handling.

## Risks
Manual object rules are easy to desynchronize from the actual source list. Cross-build behavior depends on correctly configured `CC_FOR_BUILD` and `CCLD_FOR_BUILD`. `re2c_SOURCES` is empty, so automake's normal dependency discovery is bypassed.

## Test/Build Signals
A successful `make re2c` in both native and cross-build configurations is the key signal. Packaging checks should confirm every `EXTRA_DIST` path exists.
