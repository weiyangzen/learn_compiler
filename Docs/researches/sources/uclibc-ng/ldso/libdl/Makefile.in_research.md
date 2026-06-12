# Research: sources/uclibc-ng/ldso/libdl/Makefile.in

## Purpose
Defines how uClibc builds `libdl`: compiler flags, include paths, selected architecture ELF interpreter, resolver object, static/shared object lists, and clean rules.

## Important APIs/Data Structures
Important make variables include `CFLAGS-libdl`, `CFLAGS-libdl.c`, `LDFLAGS-libdl.so`, `LIBS-libdl.so`, `libdl_DIR`, `libdl_OUT`, `libdl_SRC`, `libdl_OBJ`, `resolve`, `libdl-a-y`, `and libdl-so-y`.

## Control Flow
Make appends the `ldso/libdl subdir`, `builds libdl.c with NOT_IN_libc`, `IS_IN_libdl`, `runtime prefix`, `ldso include directories`, `optional debug flags`, `and LDSO_ELFINTERP set to the target architecture. It includes the architecture resolve.o in static libdl and selects PIC variants when DOPIC=y`.

## Dependencies
Depends on `TARGET_ARCH`, `ldso headers`, `the architecture elfinterp.c and resolve.o`, `global LIBS`, `ldso`, `shared-library format flags`, `and global feature toggles such as SUPPORT_LD_DEBUG and UCLIBC_FORMAT_DSBT_ELF`.

## Integration Points
Feeds `libdl-a-y` and `libdl-so-y` into the global library build and contributes cleanup through `objclean-y`. It directly connects architecture ldso files to the `dlopen`/`dlsym` implementation.

## Risks
If `LDSO_ELFINTERP` or `resolve` points at the wrong architecture, libdl can compile with mismatched relocation behavior. Static versus PIC object substitution must match how libc aggregates archives.

## Test/Build Signals
Successful static and shared `libdl builds across at least one architecture. Clean target should remove .o`, `.os`, `.oS`, `and .a outputs under ldso/libdl`.
