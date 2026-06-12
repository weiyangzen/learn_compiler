# Research: sources/uclibc-ng/libc/misc/search/Makefile.in

## Purpose

`Makefile.in` declares the search-library sources that become libc objects: hash search, binary tree search, linear search, and queue insertion/removal APIs.

## Important APIs and Data Structures

Important variables include `subdirs`, `CSRC-y`, `MISC_SEARCH_DIR`, `MISC_SEARCH_OUT`, `MISC_SEARCH_SRC`, `MISC_SEARCH_OBJ`, `libc-y`, `and objclean-y. CSRC-y contains generated wrapper translation units such as tsearch.c`, `lfind.c`, `insque.c`, `hcreate_r.c`, `and hsearch_r.c`.

## Control Flow

The build maps each source name in `CSRC-y` to a source path and object path, appends the object list to `libc-y`, and defines `CLEAN_libc/misc/search` to remove object variants from the output directory.

## Dependencies

It depends on top-level make variables and rules that understand `libc-y`, `objclean-y`, `and $(do_rm). It also depends on the wrapper-source pattern in this directory`, `where short public files define L_*` macros and include shared implementation files.

## Integration Points

This file is the integration point that turns `_hsearch_r.c`, `_lsearch.c`, `_tsearch.c`, `and insremque.c` into separate exported libc symbols through their wrapper translation units.

## Risks

If a wrapper source is omitted here, the corresponding public API will not be linked into libc. If a shared implementation is listed directly instead of through wrappers, multiple symbols or missing `L_*` branches could result.

## Test/Build Signals

Build signals are the presence of object files for every `CSRC-y` entry and a clean target that removes `*.o` and `*.os` products under `libc/misc/search`.
