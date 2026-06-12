# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/arm.rs

## Purpose
This ARM-specific module supplies AEABI division trampolines and AEABI memory helper symbols.

## Important APIs/Data Structures
It declares external compiler-builtins division helpers and `__aeabi_idiv`, then defines naked custom-ABI functions `__aeabi_uidivmod`, `__aeabi_uldivmod`, `__aeabi_idivmod`, and `__aeabi_ldivmod`. It also exports `__aeabi_memcpy*`, `__aeabi_memmove*`, `__aeabi_memset*`, and `__aeabi_memclr*` variants.

## Control Flow
Division trampolines adapt AEABI register/stack conventions to existing division helpers, storing remainder outputs where needed. Memory wrappers forward to crate `mem` functions, with 4-byte aligned memcpy/memset variants performing word loops before tail-calling the generic byte routine.

## Dependencies
It depends on `core::arch::naked_asm!`, the `intrinsics!` macro, crate memory intrinsics, ARM AAPCS ABI support, and target cfgs for Apple/MSVC exclusions.

## Integration Points
These symbols satisfy ARM compiler runtime ABI expectations and connect codegen-emitted AEABI calls to generic compiler-builtins implementations.

## Risks
Naked trampoline stack layouts and register restoration are fragile. Word-copy fast paths assume alignment promised by the AEABI variant. Apple and MSVC cfg exclusions must match platform symbol ownership.

## Test/Build Signals
ARM target builds and `builtins-test` division/memory tests provide behavior coverage; symbol-check validates exported symbol sets under feature combinations.
