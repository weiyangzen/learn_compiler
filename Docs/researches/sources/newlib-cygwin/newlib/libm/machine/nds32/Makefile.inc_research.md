# Research: sources/newlib-cygwin/newlib/libm/machine/nds32/Makefile.inc

## Purpose

This automake fragment conditionally adds NDS32 hardware square-root wrappers to `libm.a` when configure detects matching FPU extensions.

## Important APIs/Data Structures

- `%C%_src` starts empty.
- `HAS_NDS32_FPU_DP` appends `%D%/w_sqrt.S`.
- `HAS_NDS32_FPU_SP` appends `%D%/wf_sqrt.S`.
- `libm_a_SOURCES += $(%C%_src)` adds the selected assembly files.

## Control Flow

Configure-time conditionals decide whether single-precision and/or double-precision FPU support exists, then automake includes only the compatible assembly wrappers.

## Dependencies

It depends on `acinclude.m4` defining `HAS_NDS32_FPU_SP` and `HAS_NDS32_FPU_DP`, plus Newlib's automake variables.

## Integration Points

This is the build bridge between NDS32 FPU feature detection and the math wrapper assembly files.

## Risks

Incorrect conditionals can assemble instructions unsupported by the target or omit available hardware sqrt acceleration. The source list is intentionally empty for non-FPU configurations.

## Test/Build Signals

Build signals include configure results matching the target compiler macros and only the supported sqrt assembly objects appearing in the libm archive.
