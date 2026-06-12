# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/sync/arm_linux.rs

## Purpose
Implements legacy ARM Linux `__sync_*` atomic builtins using kernel user helper functions.

## Important APIs/Data Structures
Defines wrappers for `__kuser_cmpxchg` and `__kuser_memory_barrier` at fixed kernel-provided addresses. Helpers align subword pointers, compute shift/mask pairs, extract/insert subword values, and perform atomic load/RMW/CMPXCHG. Macros generate exported functions, and `arm_thumb_shared.rs` supplies the builtin list.

## Control Flow
Read-modify-write loops load an aligned 32-bit word, extract the requested byte/halfword/word, compute a new value, insert it back, and retry `__kuser_cmpxchg` until it succeeds. Compare-exchange loops return early on mismatch. `__sync_synchronize` calls the kernel memory barrier helper.

## Dependencies
Depends on ARM Linux kuser helper ABI, `AtomicU32`, inline assembly for special relaxed aligned loads of subword locations, endianness cfgs, and shared macro invocations.

## Integration Points
Included by `sync/mod.rs` for ARM Linux configurations that need software `__sync` builtins. It exports the GCC/LLVM legacy atomic ABI.

## Risks
Fixed kuser addresses are platform-specific. Subword operations can touch bytes outside the nominal object, so alignment and page assumptions matter. Memory ordering must match legacy `__sync` expectations.

## Test/Build Signals
Build should target the intended ARM Linux cfg. Tests should cover byte, halfword, and word atomics, all generated operations, compare-exchange success/failure, contention retry behavior, big/little endian shifts, and memory barrier emission.
