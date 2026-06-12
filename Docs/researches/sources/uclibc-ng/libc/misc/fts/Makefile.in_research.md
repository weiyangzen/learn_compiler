# Research: sources/uclibc-ng/libc/misc/fts/Makefile.in

## Purpose
`Makefile.in` selects the BSD-derived FTS implementation for uClibc builds when FTS support is enabled.

## Important APIs/Data Structures
- `subdirs += libc/misc/fts` registers the directory.
- `CSRC-y := fts.c` declares the only source in this component.
- `MISC_FTS_DIR`, `MISC_FTS_OUT`, `MISC_FTS_SRC`, `and MISC_FTS_OBJ` derive source and object paths.
- `libc-$(UCLIBC_HAS_FTS) += $(MISC_FTS_OBJ)` gates inclusion on `UCLIBC_HAS_FTS`.
- `CLEAN_libc/misc/fts` removes generated object variants.

## Control Flow
The file builds the object list from `fts.c`, appends it to libc only when `UCLIBC_HAS_FTS` expands to `y`, and registers a directory-specific clean rule. It has no compile recipe of its own; shared makerules consume the variables.

## Dependencies
- uClibc configuration symbol `UCLIBC_HAS_FTS`.
- Top-level make variables `top_srcdir`, `top_builddir`, `libc-y`, `and objclean-y`.
- The listed implementation file `fts.c`.

## Integration Points
- Exposes the `fts_open`, `fts_read`, `fts_children`, `fts_set`, `and fts_close` implementation to libc builds.
- Keeps FTS optional so small libc configurations can omit the walker API.

## Risks
- If `UCLIBC_HAS_FTS` is off, headers may still exist but symbols will not link.
- Object path derivation must stay aligned with the directory layout or clean/build outputs diverge.
- Adding more FTS sources requires updating `CSRC-y`; otherwise they are invisible to the build.

## Test/Build Signals
- Enabled FTS builds should produce `libc/misc/fts/fts.o` and shared variants as configured.
- Disabled FTS builds should not add the FTS object to `libc-y`.
- The clean target should remove `*.o` and `*.os` under the FTS output directory.
