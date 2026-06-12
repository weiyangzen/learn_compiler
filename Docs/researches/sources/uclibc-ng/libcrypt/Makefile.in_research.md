# Research: sources/uclibc-ng/libcrypt/Makefile.in

## Purpose

`libcrypt/Makefile.in` defines how uClibc-ng selects, compiles, and cleans the `libcrypt` implementation. It maps crypt-related configuration variables to source files and converts those sources into archive and shared-library object lists.

## Important APIs and Data Structures

- `subdirs += libcrypt` registers the subdirectory with the larger build.
- `CFLAGS-libcrypt := -DNOT_IN_libc -DIS_IN_libcrypt $(SSP_ALL_CFLAGS)` marks compilation as outside libc but inside libcrypt and adds stack-protector flags.
- `libcrypt_DIR` and `libcrypt_OUT` identify source and build directories.
- `libcrypt_SRC-$(UCLIBC_HAS_CRYPT_IMPL) selects crypt.c`, `des.c`, `and md5.c`.
- `libcrypt_SRC-$(UCLIBC_HAS_SHA256_CRYPT_IMPL)` and `libcrypt_SRC-$(UCLIBC_HAS_SHA512_CRYPT_IMPL)` select SHA crypt implementations.
- `libcrypt_SRC-$(UCLIBC_HAS_CRYPT_STUB)` selects `crypt_stub.c`.
- `libcrypt-a-y` and `libcrypt-so-y` define archive and shared object membership, with PIC handling controlled by `DOPIC`.
- `CLEAN_libcrypt` removes generated object, archive, and combined-object artifacts.

## Control Flow

The make fragment initializes an empty conditional source list, appends files according to configuration variables, prefixes each selected file with `libcrypt_DIR`, and derives object paths under `libcrypt_OUT`. If `DOPIC` is enabled, archive membership uses `.os` PIC objects; otherwise it uses `.o`. Shared-library membership always uses `.os`.

The explicit `$(libcrypt_OUT)/libcrypt.oS` rule depends on all selected sources, removes any old combined object, and invokes `$(compile-m)`. The cleanup hook appends `CLEAN_libcrypt` to `objclean-y`, allowing the common build to remove generated libcrypt outputs.

## Dependencies

This file depends on global build variables and recipes from `Rules.mak and Makerules`, `including top_srcdir`, `top_builddir`, `DOPIC`, `Q`, `RM`, `compile-m`, `do_rm`, `SSP_ALL_CFLAGS`, `and the UCLIBC_HAS_* feature variables. It depends on sibling source files such as crypt.c`, `des.c`, `md5.c`, `SHA implementations`, `and crypt_stub.c` being present when selected.

## Integration Points

The fragment determines whether libcrypt is a real implementation, a stub-only library, or an implementation augmented with SHA-256/SHA-512 crypt variants. Its `-DNOT_IN_libc` and `-DIS_IN_libcrypt` flags affect internal header behavior and symbol visibility. The object variables are consumed by the common uClibc library rules to assemble static and shared libcrypt artifacts.

## Risks

Configuration combinations can select overlapping or incompatible implementations if the broader Kconfig layer does not enforce exclusivity between full crypt and stub modes. `crypt.c` has conditional dispatch for SHA variants, so selecting SHA source files without matching preprocessor definitions would compile code that is not reachable, while defining dispatch without selected objects would break linking. The combined-object rule depends on the complete source list rather than object list, so changes in generated headers or included table files must be covered elsewhere by dependency generation.

## Test and Build Signals

Build signals include successful static and shared builds for full DES/MD5 crypt, SHA-256-enabled crypt, SHA-512-enabled crypt, stub-only crypt, and PIC/non-PIC combinations. Link validation should confirm that `crypt`, `setkey`, `and encrypt resolve from the intended object set and that no duplicate crypt() definition appears when stub and full implementations are configured. Clean testing should verify CLEAN_libcrypt removes .o`, `.os`, `.oS`, `and .a` artifacts under the libcrypt output directory.
