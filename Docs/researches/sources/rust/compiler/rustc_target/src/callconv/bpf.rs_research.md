# Research: sources/rust/compiler/rustc_target/src/callconv/bpf.rs

## Purpose
Implements BPF calling convention adjustments for foreign ABI and a small Rust ABI return adjustment.

## Important APIs/Data Structures
- `classify_ret`: indirect for aggregates or values wider than 64 bits; otherwise extend integers to 32 bits.
- `classify_arg`: indirect for non-rustic indirect cases, aggregates, or values wider than 64 bits; otherwise 32-bit integer extension.
- `compute_abi_info` and `compute_rust_abi_info`: foreign and Rust ABI entry points.

## Control Flow
Foreign ABI classification handles return then non-ignored arguments. Rust ABI classification only applies the return classifier. Indirect conversion uses `make_indirect`; scalar extension uses `extend_integer_width_to(32)`.

## Dependencies
Uses `rustc_abi::TyAbiInterface` and shared `ArgAbi`/`FnAbi`. A comment points to LLVM BPF calling convention tablegen.

## Integration Points
`FnAbi::adjust_for_foreign_abi` calls this for `Arch::Bpf`; `adjust_for_rust_abi` calls `compute_rust_abi_info`.

## Risks
The 64-bit size cutoff and aggregate indirection must match BPF backend calling convention. Wider scalar handling is conservative but may affect interop expectations.

## Test/Build Signals
Tests should cover aggregate and >64-bit indirect passing, small scalar extension, ignored arguments, and Rust ABI return-only behavior.
