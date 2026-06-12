# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_l2size.c

## Purpose
Default secondary-cache sizing hook for HAL cache geometry.

## Important APIs/data structures
Defines `__def_cache_size_hook` and weak alias `__cache_size_hook`. Updates `mips_scache_ways`, `mips_scache_linesize`, and `mips_scache_size`; may call a UHI boot-failure path for unsupported memory-mapped L2 configuration.

## Control flow
If Config3/4/5 do not indicate memory-mapped L2 config, it reads Config2 S-cache fields and computes size. If Config5 says L2C exists but no CM3-specific code is linked, it calls a noreturn `__boot_fail` loop reporting cache configuration error through UHI.

## Dependencies
Depends on `cache.h`, MIPS CP0 Config registers, and `<mips/uhi_syscalls.h>`.

## Integration points
Called by `mips_size_cache`; replaced by `mips_cm3_l2size.c` when CM3 support is linked.

## Risks
Memory-mapped L2 targets without the override cannot proceed and intentionally boot-fail. Config2 decoding must match CPU architecture encodings.

## Test/build signals
Test Config2-only secondary cache sizing, no-S-cache targets, and boot-failure behavior when Config5 L2C is set without an override.
