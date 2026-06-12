# Research: sources/newlib-cygwin/config/acinclude.m4

## Purpose
`config/acinclude.m4` collects legacy Cygwin/newlib Autoconf macros for cross-compiler checks, in-tree library discovery, simulator discovery, endian detection, and libgcc path detection.

## Important APIs/data structures
Important macros include `CYG_AC_PROG_CXX_CROSS`, `CYG_AC_PROG_GXX_WORKS`, `CYG_AC_PROG_CC_CROSS`, `CYG_AC_PROG_GCC_WORKS`, `CYG_AC_PATH_BFD`, `CYG_AC_PATH_LIBERTY`, `CYG_AC_PATH_OPCODES`, `CYG_AC_PATH_DEJAGNU`, `CYG_AC_PATH_INTL`, `CYG_AC_PATH_SIM`, `CYG_AC_PATH_LIBIBERTY`, `CYG_AC_PATH_DEVO`, `CYG_AC_PATH_ILU`, `CYG_AC_C_ENDIAN`, and `CYG_AC_PATH_LIBGCC`. They substitute variables such as `BFDHDIR`, `BFDLIB`, `LIBERTY`, `OPCODESLIB`, `RUNTESTDIR`, `INTLLIB`, `SIMLIB`, `ENDIAN`, and `LIBGCC`.

## Control flow
Most macros search upward through a fixed `dirlist`, cache the first matching header/library/build directory, and emit include or library flags. Compiler macros use `--print-libgcc` and expected GCC support files to decide whether a cross compiler is usable.

## Dependencies
Dependencies include Autoconf 2.x macros, GCC-style compiler drivers, source-tree sibling directories such as `bfd`, `opcodes`, `intl`, `sim`, and shell tools including `sed` and `pwd`.

## Integration points
Subdirectory `configure.ac` files include these macros to wire local builds against sibling libraries and testing infrastructure without requiring installed copies.

## Risks
The upward relative search is brittle in unusual build layouts. Some macros assume old GCC layouts such as `lib/gcc-lib`, `specs`, and `cc1plus`, which may not match modern toolchains.

## Test/build signals
Configure output should report found paths or `none`, and generated makefiles should contain substituted include/library flags. Cross-compiler failures appear as `non-working cross compiler` configure errors.
