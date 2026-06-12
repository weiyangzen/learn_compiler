# Research: sources/rust/compiler/rustc_ty_utils/src/abi.rs

## Purpose
This file computes function ABI descriptions for function pointers and concrete instances, including Rust/foreign ABI adjustment, coroutine lowering signatures, argument attributes, virtual call receiver handling, and deduced parameter attributes.

## Important APIs/Data Structures
Providers are `fn_abi_of_fn_ptr`, `fn_abi_of_instance_no_deduced_attrs`, and `fn_abi_of_instance_raw`. Key helpers include `fn_sig_for_fn_abi`, `FnAbiDesc`, `arg_attrs_for_rust_scalar`, `fn_abi_new_uncached`, `fn_abi_adjust_for_abi`, `fn_abi_adjust_for_deduced_attrs`, and `make_thin_self_ptr`.

## Control Flow
The signature builder handles fn defs, closures, coroutine closures, coroutines, vtable shims, and thread-local shims. `FnAbiDesc` normalizes signatures and records whether deduced attrs are possible. `fn_abi_new_uncached` canonicalizes the ABI, expands `RustCall` tuple arguments, lays out return and arguments, adds caller-location args, adjusts pass modes for Rust or foreign ABIs, runs sanity checks, and allocates the result. The raw instance query reuses the no-deduced result and conditionally applies deduced attrs.

## Dependencies
The file depends on `rustc_abi`, `rustc_target::callconv`, HIR coroutine kinds and attributes, `TyCtxt` layout APIs, deduced parameter attributes, language items such as `Pin`, `Poll`, `Option`, and `CoroutineState`, and target options controlling aliasing attributes.

## Integration Points
Codegen uses these queries to know how to pass and return values at ABI boundaries. Coroutine and async lowering integrate here because their callable ABI differs from type-checking signatures.

## Risks
ABI computation is high risk: pass mode, pointer attribute, unwinding, or virtual receiver mistakes can cause backend miscompiles or ABI incompatibility. The sanity checks guard some invalid combinations, especially unsized and aggregate direct passing.

## Test/Build Signals
Relevant signals are codegen ABI tests, async/coroutine codegen tests, C ABI/variadic tests, vtable call tests, and target-specific ABI tests. Debug assertions and `fn_abi_sanity_check` failures are strong regression indicators.
