# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/rdtsc.rs

## Purpose

This file exposes timestamp-counter intrinsics for x86: reading the processor time-stamp counter with RDTSC and reading it with auxiliary processor information via RDTSCP.

## Important APIs/Data Structures

The public APIs are unsafe functions `_rdtsc() -> u64` and `__rdtscp(aux: *mut u32) -> u64`. `_rdtsc` returns the 64-bit timestamp counter. `__rdtscp` returns the timestamp counter and writes `IA32_TSC_AUX` into the caller-provided pointer.

The private LLVM bindings are `rdtsc() -> u64` linked to `llvm.x86.rdtsc` and `rdtscp() -> (u64, u32)` linked to `llvm.x86.rdtscp`.

## Control Flow

`_rdtsc` directly returns the LLVM intrinsic result. `__rdtscp` calls the LLVM tuple-returning intrinsic, writes the auxiliary value through the raw pointer, and returns the timestamp. Both functions are unsafe because they expose architecture-specific behavior and, for `__rdtscp`, raw pointer writes.

## Dependencies

The file depends on LLVM x86 timestamp intrinsics and test-only `stdarch_test::assert_instr`. It has no dependency on SIMD vector types. Tests import the x86 module for public function access.

## Integration Points

`x86/mod.rs` reexports these APIs under the stable `simd_x86` feature. The functions are available as part of the base x86/x86_64 intrinsics surface and are not marked with explicit `#[target_feature]` in this file.

## Risks

The documentation highlights ordering hazards: RDTSC is not serializing, and RDTSCP waits for prior instructions but not necessarily subsequent ones. Users doing timing measurements may need fences around these calls. `__rdtscp` requires a valid writable `*mut u32`; passing an invalid pointer is undefined behavior in the wrapper.

## Test/Build Signals

Tests call `_rdtsc` and `__rdtscp`, asserting that returned counters are nonzero. Instruction emission is checked with `assert_instr(rdtsc)` and `assert_instr(rdtscp)`. The tests do not validate monotonicity or serialization behavior.
