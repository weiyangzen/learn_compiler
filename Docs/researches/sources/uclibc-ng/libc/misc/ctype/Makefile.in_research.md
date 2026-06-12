# Research: sources/uclibc-ng/libc/misc/ctype/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/ctype/Makefile.in` is the object manifest for the uClibc-ng ctype area. It records which source files become libc objects, which feature symbols gate optional code, and how clean targets remove generated objects.

## Important APIs/Data Structures

- `COM_SRC-y lists the standard ctype selectors for is*`, `tolower`, `and toupper`.
- `COM_SRC-$(UCLIBC_SUSV4_LEGACY)` adds `isascii.c` and `toascii.c`.
- `CSRC-$(UCLIBC_HAS_CTYPE_TABLES)` adds C-locale tables, table locators, assert support, and `isctype.c`.
- `CSRC-$(UCLIBC_HAS_XLOCALE)` adds `_l` variants for the common source list.
- `libc-y += $(MISC_CTYPE_OBJ)` adds the selected objects to libc.

## Control Flow

During make parsing, this fragment appends its subdirectory to `subdirs`, derives source and output paths from `top_srcdir` and `top_builddir`, builds an object list with `patsubst` or explicit names, appends those objects to the relevant libc aggregate, and registers a directory-specific clean rule.

## Dependencies

It depends on make variables supplied by `Rules.mak` and configuration symbols such as `UCLIBC_HAS_*`, plus the source files named in the fragment.

## Integration Points

It controls which selector files include `ctype.c`, and therefore which ctype APIs, table objects, and locale-aware variants are present in the libc build.

## Risks

The main risks are feature-gate drift, stale object lists, and cleanup patterns that do not match every generated suffix. Wildcard-based manifests can also pick up new C files unintentionally, while explicit manifests can forget new files.

## Test/Build Signals

Build signals are the expansion of the `libc-y`, `libc-static-y`, `libc-shared-y`, `or feature-specific aggregate variables and successful execution of the matching CLEAN_*` target.
