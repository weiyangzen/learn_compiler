# Research: sources/rust/compiler/rustc_codegen_cranelift/src/common.rs

## Purpose
`common.rs` defines shared codegen utilities and the central `FunctionCx` context used across cg_clif function lowering. It maps Rust types to Cranelift types, creates wrapper functions, handles stack slots and debug locations, and supplies layout/ABI helper contexts for fully monomorphized code.

## Important APIs and Data Structures
- `pointer_ty`, `scalar_to_clif_type`, `clif_type_from_ty`, and `clif_pair_type_from_ty` map Rust layout/types to Cranelift `Type`s.
- `codegen_icmp_imm` works around `i128` immediate comparison limitations.
- `codegen_bitcast`, `type_zero_value`, `type_min_max_value`, and `type_sign` provide generic numeric helpers.
- `create_wrapper_function` emits an exported function that forwards to an imported callee.
- `FunctionCx` contains module, rustc context, target info, constants, MIR/function ABI, Cranelift builder, block/local maps, debug state, and inline asm accumulation.
- `FullyMonomorphizedLayoutCx` implements rustc layout and ABI helper traits for monomorphized contexts.

## Control Flow
Type helpers are pure mapping functions used during signature, local, cast, and value lowering. `create_wrapper_function` declares wrapper/callee symbols, builds a block with params matching the signature, calls the callee, returns results, and defines the wrapper. `FunctionCx` methods monomorphize MIR values, resolve blocks/locals, allocate aligned stack slots, set source locations, and compute caller locations. Stack slot creation uses direct Cranelift slots when requested alignment is within target ABI guarantees and dynamic realignment otherwise.

## Dependencies
The file depends on rustc layout traits, target spec traits, Cranelift frontend/module types, local constants/debug contexts, and the shared prelude definitions for MIR, `CPlace`, `CValue`, `Pointer`, and Cranelift IR.

## Integration Points
`base.rs` constructs `FunctionCx`; nearly every listed codegen module receives it. `allocator.rs` uses `create_wrapper_function`. ABI, casts, constants, debuginfo, numeric operations, and panic paths all depend on these type and context helpers.

## Risks
Type mapping must match Rust layout assumptions, especially wide pointers, scalar pairs, pointer width, and `i128`. Dynamic stack realignment is sensitive to target ABI alignment. Layout and ABI error handling distinguishes user-facing fatal errors from compiler bugs; changing it can affect diagnostics. `FunctionCx::get_local_place` assumes prelude/local setup is complete.

## Test/Build Signals
Signals include verifier success, stack alignment-sensitive tests, pointer-width targets, wide pointer handling, tuple scalar pairs, wrapper functions, debug line generation, and any panic around missing locals or unsupported type mappings.
