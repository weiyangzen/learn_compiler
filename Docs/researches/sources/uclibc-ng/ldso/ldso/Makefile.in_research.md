# Research: sources/uclibc-ng/ldso/ldso/Makefile.in

## Purpose
Defines the build recipe for the uClibc-ng runtime dynamic loader shared object.

## Important APIs/Data Structures
Sets `subdirs`, `CFLAGS-rtld`, `per-arch flags`, `CFLAGS-ldso.c`, `linker flags for $(UCLIBC_LDSO_NAME).so`, `ldso_FULL_NAME`, `source/object variables`, `ldso-y`, `lib-so-y`, `and CLEAN_ldso/ldso`.

## Control Flow
The fragment adds the target-arch subdirectory, builds rtld C and assembly object lists, archives them into `$(UCLIBC_LDSO_NAME)_so.a`, links the loader shared object with `_start` as entry, creates compatibility symlinks, and defines cleanup patterns.

## Dependencies
Depends on build variables from top-level rules: `TARGET_ARCH`, `UCLIBC_LDSO_NAME`, `VERSION`, `ABI_VERSION`, `DODEBUG`, `MULTILIB_DIR`, `LDFLAGS`, `SSP_DISABLE_FLAGS`, `and format/prelink/debug options. It depends on ldso.c`, `dl-vdso.c`, `arch *.S`, and included source prerequisites.

## Integration Points
This is the main build integration for architecture startup and resolver assembly. It injects `LDSO_ELFINTERP="$(TARGET_ARCH)/elfinterp.c"` so generic loader source includes the right relocation interpreter.

## Risks
Arch-specific compiler flags are correctness requirements, not optimizations: ARM disables unwind tables, ARC may need `-mno-long-calls`, `and bfin needs freestanding mode. Linker flags enforce -z now`, `-Bsymbolic`, and no undefined symbols; relaxing them can break early startup.

## Test/Build Signals
Cross-builds for each target architecture are the primary validation. The link should produce versioned loader symlinks in `lib`, and `CLEAN_ldso/ldso` should remove generated objects and archives.
