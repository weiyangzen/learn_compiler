# Research: sources/rust/compiler/rustc_target/src/callconv/avr.rs

## Purpose
Implements the current LLVM-frontend AVR calling convention used by rustc. The file documents that it follows Clang's default ABI behavior rather than AVR-GCC compatibility.

## Important APIs/Data Structures
- `classify_ret_ty`: returns aggregates indirectly.
- `classify_arg_ty`: passes non-rustic indirect cases and aggregates indirectly.
- `compute_abi_info`: module entry point.

## Control Flow
The entry point classifies a non-ignored return first, then iterates non-ignored arguments. Aggregate return and argument types become indirect. Arguments that `pass_indirectly_in_non_rustic_abis` also become indirect. Scalars otherwise keep their default pass mode.

## Dependencies
Uses `rustc_abi::TyAbiInterface` and `crate::callconv::{ArgAbi, FnAbi}`. The module-level docs reference Clang's default ABI and LLVM AVR ABI work.

## Integration Points
`FnAbi::adjust_for_foreign_abi` calls this for `Arch::Avr`. It relies on generic `ArgAbi` helpers rather than AVR-specific register modeling.

## Risks
The file explicitly states the ABI may not match AVR-GCC. Any binary-compatibility goal with AVR-GCC requires revisiting this implementation after upstream LLVM/Clang support changes.

## Test/Build Signals
Tests should assert current behavior, especially aggregate indirection. Compatibility tests against AVR-GCC should be treated as expected failures or future-work signals unless the ABI is updated.
