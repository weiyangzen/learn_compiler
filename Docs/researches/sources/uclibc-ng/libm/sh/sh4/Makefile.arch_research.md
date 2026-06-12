# Research: sources/uclibc-ng/libm/sh/sh4/Makefile.arch

## Purpose
- Defines architecture-specific libm object selection.
- The file is declarative build metadata rather than runtime code, so its behavior is expressed through make variables, includes, and generated targets.

## Important APIs/Data Structures
- Non-comment make statements include: `ifeq ($(UCLIBC_HAS_FENV),y); libm_ARCH_CSRC:=$(wildcard $(libm_SUBARCH_DIR)/*.c); libm_ARCH_COBJ:=$(patsubst $(libm_SUBARCH_DIR)/%.c,$(libm_SUBARCH_OUT)/%.o,$(libm_ARCH_CSRC)); libm_ARCH_SSRC:=$(wildcard $(libm_SUBARCH_DIR)/*.S); libm_ARCH_SOBJ:=$(patsubst $(libm_SUBARCH_DIR)/%.S,$(libm_SUBARCH_OUT)/%.o,$(libm_ARCH_SSRC)); endif; libm_ARCH_OBJS:=$(libm_ARCH_COBJ) $(libm_ARCH_SOBJ); ifeq ($(DOPIC),y); libm-a-y+=$(libm_ARCH_OBJS:.o=.os); else`.
- Important data structures are make variables such as source lists, object lists, flags, headers, and clean-target accumulators.

## Control Flow
- Make evaluates the top/build directory variables first, imports common rules, then expands this file to contribute sources, headers, and targets to the global build.
- Conditional blocks such as `ifneq`, `ifeq`, `and -include` select implementation or architecture-specific fragments.
- Pattern substitutions map source paths to object paths and shared/static object variants.

## Dependencies
- Depends on the uClibc top-level `Rules.mak` and `Makerules` conventions.
- Architecture make fragments and generated headers are dependencies where referenced by `include`, `-include`, or symlink rules.

## Integration Points
- Feeds the top-level uClibc build graph by appending to variables such as `subdirs`, `libpthread-a-y`, `libpthread-so-y`, `libc-static-y`, `headers-*`, and clean lists.
- For architecture-specific libm fragments, the file determines which fenv or assembly sources replace generic implementations for that target.

## Risks
- Incorrect variable expansion can silently omit required objects or include incompatible generic and architecture-specific implementations together.
- Header symlink rules and clean rules can break out-of-tree builds if top/build paths are wrong.
- Configuration-specific paths need coverage for static, shared, PIC, thread-enabled, and thread-disabled builds.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
