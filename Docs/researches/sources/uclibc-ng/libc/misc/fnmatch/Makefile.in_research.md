# Research: sources/uclibc-ng/libc/misc/fnmatch/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/fnmatch/Makefile.in` is the object manifest for the uClibc-ng fnmatch area. It records which source files become libc objects, which feature symbols gate optional code, and how clean targets remove generated objects.

## Important APIs/Data Structures

- `CSRC-y := fnmatch.c` is the complete source list.
- `libc-$(UCLIBC_HAS_FNMATCH) += $(MISC_FNMATCH_OBJ)` includes it only when fnmatch support is configured.
- Path variables derive source and output directories.
- Clean removes `.o` and `.os` products.

## Control Flow

During make parsing, this fragment appends its subdirectory to `subdirs`, derives source and output paths from `top_srcdir` and `top_builddir`, builds an object list with `patsubst` or explicit names, appends those objects to the relevant libc aggregate, and registers a directory-specific clean rule.

## Dependencies

It depends on make variables supplied by `Rules.mak` and configuration symbols such as `UCLIBC_HAS_*`, plus the source files named in the fragment.

## Integration Points

It integrates POSIX filename-pattern matching into libc behind the `UCLIBC_HAS_FNMATCH` feature gate.

## Risks

The main risks are feature-gate drift, stale object lists, and cleanup patterns that do not match every generated suffix. Wildcard-based manifests can also pick up new C files unintentionally, while explicit manifests can forget new files.

## Test/Build Signals

Build signals are the expansion of the `libc-y`, `libc-static-y`, `libc-shared-y`, `or feature-specific aggregate variables and successful execution of the matching CLEAN_*` target.
