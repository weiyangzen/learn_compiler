# Research: sources/rust/compiler/rustc_target/src/callconv/hexagon.rs

## Purpose
Implements Hexagon ABI classification for scalar extension, aggregate register returns, aggregate register-pair arguments, and stack-passed large aggregate arguments.

## Important APIs/Data Structures
- `classify_ret`: returns scalar values directly with 32-bit extension; aggregates up to 32 bits as `i32`, up to 64 bits as `i64`, larger indirectly.
- `classify_arg`: passes scalars with 32-bit extension; aggregates up to 64 bits in integer chunks and larger aggregates by stack offset.
- `compute_abi_info`: entry point.

## Control Flow
Unsized values are skipped. Arguments first honor `pass_indirectly_in_non_rustic_abis`. Aggregate return and argument sizes determine cast versus indirect/byval behavior. Large arguments use `pass_by_stack_offset(None)`, while large returns use hidden indirect return.

## Dependencies
Uses `rustc_abi::{HasDataLayout, TyAbiInterface}` and shared `ArgAbi`, `FnAbi`, `Reg`, and `Uniform`.

## Integration Points
Called by central dispatch for `Arch::Hexagon`. Its aggregate register choices correspond to Hexagon GPR and GPR-pair classes defined in `asm/hexagon.rs`.

## Risks
Large aggregate arguments and returns intentionally differ: arguments are stack byval, returns are indirect. That distinction is ABI-sensitive. The size thresholds must remain in sync with the Hexagon ABI and backend lowering.

## Test/Build Signals
Tests should cover scalar extension, aggregate return/argument thresholds at 32 and 64 bits, large aggregate stack passing, and indirect non-rustic cases.
