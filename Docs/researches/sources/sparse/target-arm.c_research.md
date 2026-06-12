# Research: sources/sparse/target-arm.c

## Purpose
`target-arm.c` defines the 32-bit ARM target descriptor, type overrides, ABI macros, and endian macros.

## Important APIs/Data Structures
It exports `const struct target target_arm`. `init_arm()` adjusts fast integer ctypes and bare-metal `int32_t`/fast8 choices. `predefine_arm()` defines `__arm__`, `__VFP_FP__`, ABI macros based on `arch_fp_abi`, and endian macros based on `arch_big_endian`.

## Control Flow
When selected, target setup calls `init_arm()` before ctype finalization effects are consumed, then `predefine_arm()` emits macros for preprocessing.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`, including globals such as `arch_os`, `arch_fp_abi`, and `arch_big_endian`.

## Integration Points
The descriptor configures LP32, unsigned `char`, `wchar` as unsigned int, 64-bit long double, and max FP alignment for the wider Sparse target system.

## Risks
Bare-metal `OS_NONE` special cases can diverge from hosted ARM ABI behavior. FP ABI macros must match command-line target options or headers may take the wrong path.

## Test/Build Signals
Signals include preprocessing ARM macros for soft, hard, and hybrid FP ABI modes, endian macro selection, and ctype sizes for hosted versus `OS_NONE`.
