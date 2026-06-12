# Research: sources/uclibc-ng/libm/Makefile.in

## Purpose
Defines the uClibc math library source inventory, feature gates, architecture overrides, wrapper multi-source objects, PIC object selection, and clean behavior.

## Important APIs/Data Structures
Key variables include `subdirs`, `CFLAGS-libm`, `libm_DIR`, `libm_OUT`, `libm_ARCH_DIR`, `libm_SUBARCH_DIR`, `FL_MSRC`, `LD_MSRC`, `libm_CSRC`, `FL_MOBJ`, `LD_MOBJ`, `libm_ARCH_OBJS`, `libm_OBJ`, `libm_MOBJ_FL`, `libm_MOBJ_LD`, `libm-a-y`, and `libm-so-y`. Feature gates include `UCLIBC_HAS_FPU`, `DO_C99_MATH`, `UCLIBC_HAS_FENV`, `UCLIBC_HAS_LONG_DOUBLE_MATH`, `UCLIBC_SUSV3_LEGACY`, and `DO_XSI_MATH`.

## Control Flow
The file includes arch/subarch make fragments only when FPU and C99 math are enabled. It selects the full C99 source list or a smaller POSIX-era list, adds fenv support helpers when enabled, appends optional XSI/bessel and legacy scalb objects, removes generic sources/objects when arch-specific replacements exist, maps source names to output paths, and populates archive/shared object lists with PIC handling. Pattern rules compile aggregated `libm.oS` plus float and long-double wrapper objects.

## Dependencies
Depends on global uClibc make infrastructure, architecture make fragments under `libm/$(TARGET_ARCH)`, and source files named in the lists. It assumes `compile-m`, `compile.m`, `compile.mi`, `do_rm`, and configuration variables are already defined.

## Integration Points
This file is the central integration point for generic libm and architecture-specific fenv/math overrides. The aarch64, arc, and arm `Makefile.arch` files in this work item append architecture objects through variables consumed here.

## Risks
Source-list edits can accidentally remove public math symbols or duplicate arch replacements. The typo-like legacy source names in the non-C99 branch must be treated carefully because they may reflect historical filenames. PIC selection must stay consistent with global shared-library rules.

## Test/Build Signals
Build signals include correct generic-vs-arch object filtering, successful wrapper builds from `float_wrappers.c` and `ldouble_wrappers.c`, and `libm-so-y` containing `.os` objects. Test signals are broad libm ABI symbol coverage plus fenv-specific tests when `UCLIBC_HAS_FENV=y`.
