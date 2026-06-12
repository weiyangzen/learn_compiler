# Research: sources/rust/library/core/src/num/imp/int_bits.rs

## Purpose

`int_bits.rs` implements internal helpers for primitive integer bit extraction and deposition. Conceptually, `extract_bits` compresses bits selected by a sparse mask, while `deposit_bits` expands low input bits into the positions selected by a sparse mask.

## Important APIs and Data Structures

- The `uint_impl!` macro generates modules for `u8`, `u16`, `u32`, `u64`, and `u128`.
- Each module exposes `extract_impl(x, sparse)` and `deposit_impl(x, sparse)` as `const fn` within `crate::num`.
- `prepare(sparse)` computes per-stage masks for `log2(BITS)` shift stages.

## Control Flow

`prepare` starts with the zero bits of the sparse mask and derives masks for each staged shift using parity/prefix-style operations. `extract_impl` masks the input, then shifts selected runs right stage by stage to compact them. `deposit_impl` runs the stages in reverse, shifting selected runs left to insert zero positions, then masks the final result with `sparse`.

## Dependencies

The file uses only primitive integer operations and module visibility within `crate::num`. No runtime tables or allocation are involved.

## Integration Points

The generated helpers back primitive integer APIs for extracting and depositing bits. They are internal implementation details rather than public modules.

## Risks

The stage-mask construction is subtle; incorrect parity or shift order corrupts bit positions for irregular masks. Because the functions are `const fn`, changes must remain const-compatible across supported integer widths.

## Test and Build Signals

Signals include property tests comparing extract/deposit against a simple reference implementation for all `u8` masks and randomized wider masks. Edge masks of zero, all ones, alternating bits, and single-bit positions should be covered.
