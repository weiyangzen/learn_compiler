# Research: sources/rust/compiler/rustc_codegen_cranelift/src/abi/pass_mode.rs

## Purpose
This module implements the concrete lowering of rustc ABI pass modes into Cranelift ABI parameters and values. It is responsible for converting direct, pair, casted, ignored, and indirect arguments between `CValue`/`CPlace` representations and the flat `Value` lists expected by Cranelift calls and function entries.

## Important APIs and Data Structures
- `ArgAbiExt` adds `get_abi_param` and `get_abi_return` to rustc `ArgAbi`.
- `reg_to_abi_param` converts rustc `Reg` descriptions into Cranelift scalar/vector `AbiParam`s.
- `apply_attrs_to_abi_param` applies sign/zero extension attributes.
- `cast_target_to_abi_params` decomposes rustc `CastTarget` structures into offset/ABI-param pairs.
- `to_casted_value` loads casted ABI fragments from a stack representation.
- `from_casted_value` reconstructs a by-reference `CValue` from incoming casted fragments.
- `adjust_arg_for_abi` lowers a `CValue` into the actual call argument values.
- `cvalue_for_param` builds a `CValue` from function-entry block params.

## Control Flow
Signature construction calls `get_abi_param` and `get_abi_return`, which pattern-match on `PassMode` and the value layout. Direct and pair modes map scalar/scalar-pair layouts to one or two ABI params. Cast mode breaks the cast target into field-sized ABI params. Indirect mode emits pointer params, using `StructArgument` for on-stack ABI struct arguments and a second metadata pointer for unsized indirect arguments.

At call sites, `adjust_arg_for_abi` asserts assignability, loads scalars/pairs directly, serializes casted values through memory, or passes pointers for indirect values. For non-owned indirect arguments it copies into a fresh stack slot because ABI ownership passes to the callee. At function entry, `cvalue_for_param` consumes block params, records comments, and reconstructs the corresponding `CValue`.

## Dependencies
The code depends on rustc call convention types (`ArgAbi`, `PassMode`, `CastTarget`, `ArgAttributes`), rustc ABI layout (`Reg`, `RegKind`, `BackendRepr`), Cranelift `AbiParam`/`ArgumentPurpose`, and local `CValue`, `CPlace`, pointer, type, and assignability helpers from the prelude and `value_and_place`.

## Integration Points
`abi/mod.rs` uses this module for signature construction, call argument lowering, function parameter lowering, and casted return handling. `returning.rs` calls `from_casted_value` and `to_casted_value` for cast-mode returns. Any change to pass-mode interpretation must remain aligned with rustc's `FnAbi` computation and Cranelift's target ABI backend.

## Risks
Incorrect offset/size handling in cast targets can corrupt aggregate ABI values. `pad_i32` is asserted unsupported, so targets or ABIs requiring it will fail. Indirect argument ownership is subtle and can cause unnecessary copies or invalid aliasing if `is_owned` is wrong. On-stack struct argument sizing aligns to pointer size and must match target ABI expectations.

## Test/Build Signals
Relevant tests include ABI lowering for scalar pairs, newtypes/aggregates passed by cast, unsized pointer metadata arguments, indirect by-value structs, and C ABI calls across supported targets. Cranelift verifier errors, assertion failures in pass-mode matching, or runtime mismatches in FFI tests are strong signals.
