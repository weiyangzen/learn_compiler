# Research: sources/rust/compiler/rustc_target/src/callconv/csky.rs

## Purpose
Implements CSKY ABI classification for returns and arguments according to the CSKY ABI manual and Clang lowering references.

## Important APIs/Data Structures
- `classify_ret`: handles sized returns; aggregates up to 64 bits return in registers, larger aggregates indirectly.
- `classify_arg`: handles sized arguments; aggregates are coerced to integer chunks and backend handles register/stack split.
- `compute_abi_info`: entry point.

## Control Flow
Unsized values are left untouched. Return aggregates larger than 64 bits become indirect; smaller aggregates cast to `i32` or uniform `i32` chunks. Non-aggregate returns extend to 32 bits. Arguments first honor `pass_indirectly_in_non_rustic_abis`; aggregate arguments cast to `i32` or uniform `i32` chunks; scalars extend to 32 bits.

## Dependencies
Uses `rustc_abi::TyAbiInterface` and shared `ArgAbi`, `FnAbi`, `Reg`, and `Uniform`.

## Integration Points
`callconv/mod.rs` calls this for `Arch::CSky`. It depends on backend lowering to handle the first four XLEN parts in registers and remaining parts on stack after integer coercion.

## Risks
The implementation assumes a 32-bit XLEN model. Aggregate argument casting delegates part of the ABI split to the backend, so backend behavior changes can alter observable ABI.

## Test/Build Signals
Tests should cover aggregate sizes <=32, 33-64, and >64 bits for returns; larger aggregate arguments; scalar extension; and non-rustic indirect cases.
