# Research: sources/uclibc-ng/libintl/Makefile.in

## Purpose
Defines feature-gated build inputs for the small libintl compatibility library.

## Important APIs/Data Structures
Important variables are `CFLAGS-libintl`, `libintl_DIR`, `libintl_OUT`, `libintl_SRC-$(UCLIBC_HAS_LIBINTL)`, `libintl_OBJ`, `libintl-a-y`, `libintl-so-y`, and `objclean-y`.

## Control Flow
When `UCLIBC_HAS_LIBINTL=y`, `libintl.c` is mapped to an output object. Depending on `DOPIC`, archive members use `.os` or `.o`; shared library objects use `.os`. The aggregate `libintl.oS` target rebuilds via `compile-m`, and `CLEAN_libintl` removes generated objects and archives.

## Dependencies
Depends on global make variables and recipes from `Rules.mak`/`Makerules`, including `DOPIC`, `SSP_ALL_CFLAGS`, `compile-m`, and `do_rm`.

## Integration Points
Controls whether the gettext stub implementation is built into libintl. Object variables are consumed by global library assembly rules.

## Risks
If `UCLIBC_HAS_LIBINTL` is disabled, no sources are built. The stubs are compatibility-oriented, so linking success does not imply real catalog translation support.

## Test/Build Signals
Build signals include `libintl.c` appearing in `libintl_SRC` when enabled, PIC object generation under `DOPIC=y`, and `CLEAN_libintl` removing output artifacts.
