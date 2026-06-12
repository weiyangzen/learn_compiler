# Research: sources/uclibc-ng/libc/misc/elf/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/elf/Makefile.in` is the object manifest for the uClibc-ng ELF support area. It records which source files become libc objects, which feature symbols gate optional code, and how clean targets remove generated objects.

## Important APIs/Data Structures

- `libc_a_CSRC = dl-support.c dl-core.c dl-iterate-phdr.c` lists ELF helper sources for static libc support.
- Per-file CFLAGS add ldso architecture and include directories for `dl-core.c` and `dl-iterate-phdr.c`.
- `libc-static-y` receives all ELF objects.
- `libc-shared-y` receives `dl-iterate-phdr.oS` for the shared libc case.
- Clean removes `.o`, `.os`, `and .oS` products.

## Control Flow

During make parsing, this fragment appends its subdirectory to `subdirs`, derives source and output paths from `top_srcdir` and `top_builddir`, builds an object list with `patsubst` or explicit names, appends those objects to the relevant libc aggregate, and registers a directory-specific clean rule.

## Dependencies

It depends on make variables supplied by `Rules.mak` and configuration symbols such as `UCLIBC_HAS_*`, plus the source files named in the fragment.

## Integration Points

It bridges libc with selected dynamic-loader support files so static and shared builds expose the required ELF program-header iteration and auxv state support.

## Risks

The main risks are feature-gate drift, stale object lists, and cleanup patterns that do not match every generated suffix. Wildcard-based manifests can also pick up new C files unintentionally, while explicit manifests can forget new files.

## Test/Build Signals

Build signals are the expansion of the `libc-y`, `libc-static-y`, `libc-shared-y`, `or feature-specific aggregate variables and successful execution of the matching CLEAN_*` target.
