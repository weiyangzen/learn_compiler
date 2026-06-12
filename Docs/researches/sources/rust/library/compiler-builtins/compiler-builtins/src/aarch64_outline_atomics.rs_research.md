# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/aarch64_outline_atomics.rs

## Purpose
This module implements AArch64 outlined atomic runtime symbols in Rust/naked assembly, dispatching to LSE instructions when enabled and otherwise falling back to LL/SC loops.

## Important APIs/Data Structures
Important items are `HAVE_LSE_ATOMICS`, `__rust_enable_lse`, test-only `set_have_lse_atomics`/`get_have_lse_atomics`, and macro families for register sizing, memory-order suffixes, LSE syntax, CAS, swap, and fetch operations. Public exported macro families include `foreach_cas`, `foreach_cas16`, `foreach_swp`, `foreach_ldadd`, `foreach_ldclr`, `foreach_ldeor`, and `foreach_ldset`.

## Control Flow
Each generated symbol first checks `HAVE_LSE_ATOMICS` with position-independent addressing and executes the appropriate LSE operation if set. Otherwise CAS loops use `ldxr/stxr` or `ldxp/stxp` for 128-bit CAS, swap loops retry until store-exclusive succeeds, and fetch-op loops load, compute, and retry storing. Macro expansion covers byte sizes, orderings, and operation names.

## Dependencies
It depends on `core::sync::atomic::AtomicU8`, `Ordering`, `core::arch::naked_asm!`, target-specific relocation syntax for ELF versus Mach-O, and crate-level intrinsic attributes such as `#[maybe_use_optimized_c_shim]`.

## Integration Points
`build.rs` emits matching optimized-C cfgs when compiler-rt C/assembly versions are available. `builtins-test/tests/lse.rs` consumes the exported foreach macros and test-only setters to validate every generated symbol.

## Risks
This is ABI- and assembly-sensitive code. Register assignments, memory-order suffixes, relocation syntax, and 16-byte CAS pair handling must match compiler-rt/libgcc contracts. Enabling LSE on CPUs without support is unsafe, so runtime feature setup must be correct.

## Test/Build Signals
AArch64 builds plus `lse.rs` tests validate behavior with LL/SC and, on capable hardware, LSE paths. Symbol-check validates duplicate/missing symbol behavior when optimized C shims are used.
