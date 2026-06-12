# Research: sources/uclibc-ng/libiconv/Makefile.in

## Purpose
Defines libiconv source selection, compile flags, archive/shared-object object lists, and clean behavior for the uClibc build.

## Important APIs/Data Structures
Important variables are `CFLAGS-libiconv`, `libiconv_DIR`, `libiconv_OUT`, `libiconv_SRC-$(UCLIBC_HAS_LIBICONV)`, `libiconv_OBJ`, `libiconv-a-y`, `libiconv-so-y`, and `objclean-y`. The C flags define `NOT_IN_libc`, `IS_IN_libiconv`, stack-protector flags, and the private include path `libiconv/include`.

## Control Flow
When `UCLIBC_HAS_LIBICONV=y`, `iconv.c` enters `libiconv_SRC`; it is mapped to output objects, optionally converted to `.os` for PIC archive builds, and always contributes PIC objects to `libiconv-so-y`. The aggregate `libiconv.oS` target removes any stale output and invokes `compile-m`; `CLEAN_libiconv` removes generated libiconv outputs.

## Dependencies
Depends on global make variables and recipes from `Rules.mak`/`Makerules`, including `DOPIC`, `SSP_ALL_CFLAGS`, `compile-m`, `do_rm`, `top_srcdir`, and `top_builddir`.

## Integration Points
Controls whether `iconv.c` is built into libiconv and where its private generated tables are found. The object variables are consumed by global archive and shared-library assembly rules.

## Risks
Feature gating means missing `UCLIBC_HAS_LIBICONV` silently produces no source objects. Include-path changes can break table includes from `iconv.c`. PIC/non-PIC object selection must stay aligned with global library rules.

## Test/Build Signals
Build signals include `UCLIBC_HAS_LIBICONV=y` producing `libiconv/iconv.o` or `.os`, and `DOPIC=y` selecting PIC archive objects. Clean validation should show `CLEAN_libiconv` removing `o`, `os`, `oS`, and `a` artifacts under `libiconv_OUT`.
