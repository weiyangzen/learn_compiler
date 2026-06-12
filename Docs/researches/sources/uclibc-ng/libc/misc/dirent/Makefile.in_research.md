# Research: sources/uclibc-ng/libc/misc/dirent/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/dirent/Makefile.in` is the object manifest for the uClibc-ng dirent area. It records which source files become libc objects, which feature symbols gate optional code, and how clean targets remove generated objects.

## Important APIs/Data Structures

- Core source groups: `CSRC` for sortable/readable APIs and `CSRC_R` for reentrant readers.
- Always-built sources: `closedir.c`, `dirfd.c`, `opendir.c`, `rewinddir.c`, `seekdir.c`, `telldir.c`, plus generated 64-bit variants.
- `MISC_DIRENT_SRC` and `MISC_DIRENT_OBJ` map sources to build outputs.
- `libc-y += $(MISC_DIRENT_OBJ)` adds all dirent objects to libc.

## Control Flow

During make parsing, this fragment appends its subdirectory to `subdirs`, derives source and output paths from `top_srcdir` and `top_builddir`, builds an object list with `patsubst` or explicit names, appends those objects to the relevant libc aggregate, and registers a directory-specific clean rule.

## Dependencies

It depends on make variables supplied by `Rules.mak` and configuration symbols such as `UCLIBC_HAS_*`, plus the source files named in the fragment.

## Integration Points

It connects directory stream allocation, iteration, sorting, and large-file variants to the libc build.

## Risks

The main risks are feature-gate drift, stale object lists, and cleanup patterns that do not match every generated suffix. Wildcard-based manifests can also pick up new C files unintentionally, while explicit manifests can forget new files.

## Test/Build Signals

Build signals are the expansion of the `libc-y`, `libc-static-y`, `libc-shared-y`, `or feature-specific aggregate variables and successful execution of the matching CLEAN_*` target.
