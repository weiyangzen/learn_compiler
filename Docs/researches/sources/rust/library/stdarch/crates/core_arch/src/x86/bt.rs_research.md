# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/bt.rs

## Purpose

This file implements x86 bit-test intrinsics that inspect, set, reset, or complement a bit in memory and return the original bit value. Unlike many scalar bit helpers, these wrappers use inline assembly because the APIs operate on memory and expose x86 BT-family instruction behavior.

## Important APIs and Data Structures

The public APIs are `_bittest`, `_bittestandset`, `_bittestandreset`, and `_bittestandcomplement`. They operate on raw pointers to `i32` memory and a bit index `i32`, returning `u8` as the old bit value from the carry flag.

There are no custom structs. A local `bt!` macro chooses the assembly memory operand spelling based on pointer width. On 32-bit targets it forces 32-bit address-size placeholders; on 64-bit targets it uses the full pointer register for addressing.

## Control Flow

Each function emits one BT-family instruction through `asm!`, then `setc` writes the carry flag into an output byte. `_bittest` uses `btl` and is marked with `options(readonly, nostack, pure, att_syntax)` because it only reads memory. The mutation forms use `btsl`, `btrl`, or `btcl` and omit `readonly` and `pure`.

There is no target-feature annotation because the BT instruction family is baseline x86. All functions are unsafe due to raw pointer memory access.

## Dependencies

The file depends on `crate::arch::asm` for inline assembly. Test-only code uses `stdarch_test::assert_instr` and imports the x86 module.

## Integration Points

This module integrates with the x86 intrinsic namespace as stable `simd_x86_bittest` APIs since 1.55.0. The function names match Intel's `_bittest*` intrinsics. Instruction assertions check for `bt`, `bts`, `btr`, and `btc`.

The inline assembly must integrate correctly with Rust's register allocation and with x86 versus x86_64 address-size differences. The `bt!` macro is the central portability point.

## Risks

Raw pointer safety is the largest risk. Callers must pass valid pointers to `i32` storage, and mutation forms require writable memory. Bit indices outside the first 32 bits can address adjacent memory according to x86 memory bit-string semantics, so callers must ensure the referenced memory range is valid for the bit index used.

Inline assembly constraints must remain exact. Incorrect operand formatting, missing memory effects, or wrong options could miscompile. The readonly function declares `pure`, so it must not have hidden side effects beyond reading the addressed memory.

Miri cannot execute this inline assembly, so tests are explicitly ignored under Miri.

## Test and Build Signals

The test module contains one plain `#[test]` per public function. Tests use a local `i32` bit pattern, call the unsafe wrappers, and assert the returned old bit and resulting repeated behavior for set/reset/complement forms. Each test has `#[cfg_attr(miri, ignore)]` because inline assembly is unsupported in Miri.

Instruction assertions validate the BT-family mnemonics. No project build was run for this report; findings are from direct inspection of the listed source file only.
