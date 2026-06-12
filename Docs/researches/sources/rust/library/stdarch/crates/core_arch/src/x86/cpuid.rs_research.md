# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/cpuid.rs

## Purpose

This file implements Rust x86 `cpuid` intrinsics. It provides a structured result type and wrappers to execute CPUID with or without a sub-leaf, plus a helper for retrieving maximum supported leaf information. These APIs expose processor feature and topology information through the stable stdarch x86 surface.

## Important APIs and Data Structures

The key data structure is `CpuidResult`, a `Copy`, `Clone`, `Debug`, `Eq`, `Ord`, `PartialEq`, and `PartialOrd` struct with public `u32` fields `eax`, `ebx`, `ecx`, and `edx`.

The public APIs are `__cpuid_count(leaf: u32, sub_leaf: u32) -> CpuidResult`, `__cpuid(leaf: u32) -> CpuidResult`, and `__get_cpuid_max(leaf: u32) -> (u32, u32)`. All are stable under `simd_x86` since 1.27.0.

## Control Flow

`__cpuid_count` first panics when `cfg!(target_env = "sgx")`, because CPUID cannot be used in SGX. It then declares outputs for all four registers and executes inline assembly.

The assembly differs by target architecture. On x86, it moves `ebx` into a scratch output register, executes `cpuid`, then exchanges the scratch register with `ebx`. On x86_64, it performs the analogous operation with `rbx`. This avoids clobbering a register LLVM may reserve internally. Inputs are `leaf` in `eax` and `sub_leaf` in `ecx`; outputs are captured into the `CpuidResult`.

`__cpuid` delegates to `__cpuid_count(leaf, 0)`. `__get_cpuid_max` calls `__cpuid`, destructures `eax` and `ebx`, and returns them as a tuple.

## Dependencies

The production dependency is `crate::arch::asm`. Test-only code imports `stdarch_test::assert_instr`, although this source file has no local behavior test module in the inspected contents.

## Integration Points

The module integrates with Rust's public x86 architecture intrinsics. Its documentation explains Intel and AMD CPUID leaf behavior, including basic versus extended leaves and unsupported leaf behavior.

Inline assembly is the main compiler integration point. The `assert_instr(cpuid)` attributes on `__cpuid_count` and `__cpuid` check that codegen includes the CPUID instruction. The careful handling of `ebx`/`rbx` is required for compatibility with LLVM register allocation and position-independent code conventions.

## Risks

CPUID is inherently platform-sensitive: results depend on CPU, hypervisor, OS, and leaf/sub-leaf support. The function intentionally returns raw register values rather than interpreting them, so downstream users must handle vendor differences and invalid leaves.

The SGX panic is a behavioral edge case. Code that calls these APIs in SGX will panic rather than returning a synthetic value. Inline assembly register handling is also fragile; simplifying the `ebx` preservation sequence could break on targets where LLVM reserves that register.

The file uses `options(nostack, preserves_flags)`, so the assembly must continue to respect those constraints.

## Test and Build Signals

Instruction assertions on the CPUID wrappers provide the main local build signal. The helper `__get_cpuid_max` has no instruction assertion itself because it delegates to `__cpuid`. No local behavioral tests appear in this file, and no project build was run for this report; findings are from direct inspection of the listed source file only.
