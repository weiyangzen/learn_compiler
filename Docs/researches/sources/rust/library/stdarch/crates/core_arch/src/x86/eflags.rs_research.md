# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/eflags.rs

## Purpose

This file implements deprecated x86 intrinsics for reading and writing EFLAGS/RFLAGS. The APIs are hidden from documentation and deprecated in favor of inline assembly, but remain present for compatibility with the stable `simd_x86` surface.

## Important APIs and Data Structures

The public APIs are architecture-specific overloads of `__readeflags` and `__writeeflags`. On `target_arch = "x86"`, `__readeflags() -> u32` and `__writeeflags(eflags: u32)` operate on 32-bit EFLAGS using `pushfd` and `popfd`. On `target_arch = "x86_64"`, `__readeflags() -> u64` and `__writeeflags(eflags: u64)` operate on RFLAGS using `pushfq` and `popfq`.

There are no custom data structures. The APIs are unsafe because writing flags can alter processor state in ways Rust cannot validate.

## Control Flow

`__readeflags` emits assembly that pushes the flags register to the stack and pops it into a general-purpose output register. `__writeeflags` pushes the provided value and pops it into the flags register. All functions are `#[inline(always)]`, stable since Rust 1.27.0, deprecated since 1.29.0, hidden from docs, and target-gated with `#[cfg(target_arch = "...")]`.

## Dependencies

The production dependency is `crate::arch::asm`. The test module imports the x86 module and uses normal Rust `#[test]`.

## Integration Points

These functions integrate with legacy x86 intrinsic compatibility. They are intentionally deprecated with the note "See issue #51810 - use inline assembly instead", so new code should call `asm!` directly rather than depend on these wrappers.

The assembly uses AT&T syntax and `options(nomem, att_syntax)`. Unlike feature-specific SIMD modules, there are no instruction assertion attributes here.

## Risks

Writing EFLAGS/RFLAGS is risky because some flags are reserved, privileged, or have process-control effects. The wrapper performs no validation, masking, or privilege handling. Incorrect values can fault or alter execution state.

The `nomem` assembly option relies on the push/pop stack manipulation being treated as not observable memory for the compiler's purposes. Since these are deprecated compatibility wrappers, changes should be conservative.

Tests only check read-write-read stability for the current flags value; they do not cover arbitrary flag mutations and cannot validate privileged or reserved bits.

## Test and Build Signals

The test module reads flags, writes the same value back, reads again, and asserts equality. It allows deprecated API use and is ignored under Miri because inline assembly is unsupported. No project build was run for this report; findings are from direct inspection of the listed source file only.
