# Research: sources/sparse/target-arm64.c

## Purpose
`target-arm64.c` defines the AArch64 target descriptor, code-model defaults, endian macros, and code-model predefines.

## Important APIs/Data Structures
The exported descriptor is `target_arm64`. `init_arm64()` defaults unknown code model to `CMODEL_SMALL`. `predefine_arm64()` emits `__aarch64__`, endian macros, and `__AARCH64_CMODEL_*__` based on `arch_cmodel`.

## Control Flow
Target setup invokes `init_arm64()` to normalize `arch_cmodel`, then preprocessing calls `predefine_arm64()`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h` for target descriptors, ctype pointers, and architecture globals.

## Integration Points
The target is LP64, unsigned-char, supports int128, and sets `wchar` to unsigned int. It is selected through the central target registry.

## Risks
Only large, small, and tiny code models are named; unknown enum values silently skip the code-model macro. Endian defaults are little-endian unless target configuration overrides `arch_big_endian`.

## Test/Build Signals
Signals include `__aarch64__`, `__AARCH64EL__`/`__AARCH64EB__`, code model macro output, and int128 availability.
