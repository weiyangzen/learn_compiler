# Research: sources/uclibc-ng/libc/misc/ftw/Makefile.in

## Purpose
`Makefile.in` selects the file-tree-walk API objects, including both ordinary and large-file variants.

## Important APIs/Data Structures
- `CSRC-y := ftw.c ftw64.c` includes the base and LFS wrapper compilation units.
- `libc-$(findstring y,$(UCLIBC_HAS_FTW)$(UCLIBC_HAS_NFTW))` links these objects if either public API family is enabled.
- `MISC_FTW_*` variables map source names to build output paths.
- `CLEAN_libc/misc/ftw` removes generated object variants.

## Control Flow
The local make logic unconditionally names both source files, then conditionally contributes their objects to libc when at least one of `ftw` or `nftw` support symbols is enabled. The C files contain their own `#ifdef` gates for individual entry points.

## Dependencies
- uClibc symbols `UCLIBC_HAS_FTW` and `UCLIBC_HAS_NFTW`.
- The listed `ftw.c` implementation and `ftw64.c` LFS wrapper.
- Top-level makerules for compiling and cleaning.

## Integration Points
- Builds `ftw`, `nftw`, `ftw64`, `and nftw64` symbols depending on C-level feature gates.
- Ties descriptor-limited directory traversal support into libc when configured.

## Risks
- The make gate is broader than individual APIs; mismatches with C-level `#ifdef`s can produce objects without all expected symbols.
- Always listing `ftw64.c` means LFS macro compatibility must remain correct even if only non-64-bit entry points are used.
- Clean coverage must include all object suffixes emitted by shared/static builds.

## Test/Build Signals
- A build with either FTW or NFTW enabled should compile `ftw.o` and `ftw64.o`.
- A build with both disabled should omit this directory from `libc-y`.
- Verbose output should show the same object names derived from `CSRC-y`.
