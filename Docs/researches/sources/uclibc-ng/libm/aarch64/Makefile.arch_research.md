# Research: sources/uclibc-ng/libm/aarch64/Makefile.arch

## Purpose
Architecture make fragment for adding `aarch64`-specific libm sources, primarily fenv implementations, to the common libm build.

## Important APIs/Data Structures
Defines `libm_ARCH_SRC` from all C files in `$(libm_ARCH_DIR)`, maps them to `libm_ARCH_OBJ`, assigns `libm_ARCH_OBJS`, and appends either `.os` or `.o` objects to `libm-a-y` while appending `.os` objects to `libm-so-y`.

## Control Flow
The fragment only activates inside `ifeq ($(UCLIBC_HAS_FENV),y)`. When enabled, wildcard source discovery captures every `.c` in the arch directory; PIC configuration decides archive object suffixes, and shared library objects are always PIC.

## Dependencies
Depends on variables provided by `libm/Makefile.in`: `libm_ARCH_DIR`, `libm_ARCH_OUT`, `DOPIC`, `libm-a-y`, and `libm-so-y`.

## Integration Points
Included by `libm/Makefile.in` when `UCLIBC_HAS_FPU=y` and `DO_C99_MATH=y`; it supplies arch-specific fenv objects that can replace generic libm objects.

## Risks
Wildcard source selection means adding any `.c` file in the arch directory automatically changes libm contents. If `UCLIBC_HAS_FENV` is off, these files are not built even if present.

## Test/Build Signals
Build signals include `aarch64` fenv objects appearing in `libm_ARCH_OBJS` only when fenv is enabled, and correct `.os` selection under `DOPIC=y`.
