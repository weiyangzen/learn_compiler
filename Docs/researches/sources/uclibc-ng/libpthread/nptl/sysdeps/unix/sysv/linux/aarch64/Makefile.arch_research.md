# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/Makefile.arch

## Purpose
Participates in the recursive uClibc NPTL build, selecting architecture or sysdeps objects, generated headers, install links, and clean targets for this source subtree.

## Important APIs/data structures
Build variables and target lists are the primary API: object lists, `subdirs`, `libpthread-*`, `libc-*`, `librt-*`, generated headers, and clean targets.

## Control flow
The make fragment is evaluated by the parent build, adds subdirectories or object names, filters arch overrides from generic lists, and registers generated headers/clean targets.

## Dependencies
Local includes/dependencies: none directly visible. It depends on top-level uClibc make variables such as `TARGET_ARCH`, `TARGET_SUBARCH`, `top_srcdir`, `top_builddir`, `DOPIC`, and feature toggles.

## Integration points
Integrated by inclusion from higher-level libpthread/nptl makefiles; it decides which objects enter libc, libpthread, and librt.

## Risks
Object filtering or subarch path mistakes can select duplicate generic/arch implementations or omit required generated headers.

## Test/build signals
Build signals are make expansion, object list contents, generated header creation, and clean targets. Useful checks are a configured build for the target arch and inspection that generic objects are filtered when arch overrides exist.
