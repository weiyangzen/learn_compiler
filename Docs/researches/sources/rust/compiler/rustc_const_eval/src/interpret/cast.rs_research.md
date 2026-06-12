# Research: sources/rust/compiler/rustc_const_eval/src/interpret/cast.rs

## Purpose
This file implements MIR cast execution for the interpreter. It covers scalar numeric casts, pointer/provenance casts, function and closure pointer reification, transmutes, subtyping copies, and pointer unsizing for slices, trait objects, and generic wrapper ADTs.

## Important APIs/Data Structures
- `cast` dispatches on `mir::CastKind`.
- Numeric helpers: `int_to_int_or_float`, `float_to_float_or_int`, `cast_from_int_like`, and `cast_from_float`.
- Pointer helpers: `ptr_to_ptr`, `pointer_expose_provenance_cast`, and `pointer_with_exposed_provenance_cast`.
- Unsizing helpers: `unsize_into_ptr` and `unsize_into`.
- It uses `Immediate`, `ImmTy`, `OpTy`, `PlaceTy`, `FnVal`, `PointerCoercion`, and machine provenance hooks.

## Control Flow
The dispatcher computes the cast layout, then routes unsizing, pointer provenance exposure/reconstruction, int/float casts, raw pointer casts, function pointer reification, closure-to-fn-pointer coercion, unsafe fn pointer coercion, or transmute/subtype copy. Numeric conversions read immediates and write converted scalar immediates. Pointer-to-pointer casts preserve wide pointers when sizes match or drop metadata for supported wide-to-thin raw pointer casts. Provenance exposure calls `M::expose_provenance`; exposed-address-to-pointer calls `M::ptr_from_addr_cast`. Unsizing handles array-to-slice metadata, sized-to-dyn vtable creation, dyn upcasts through vtable entries, and recursive ADT field unsizing.

## Dependencies
The file depends on rustc MIR cast kinds, adjustment `PointerCoercion`, apfloat conversions, integer layout helpers, interpreter read/write/projection APIs, monomorphization checks, vtable APIs, and `Machine` provenance methods.

## Integration Points
The interpreter statement evaluator calls `cast` for MIR casts. `call.rs` and trait-object dispatch rely on the same vtable and pointer representation conventions. `machine.rs` determines whether provenance exposure is allowed in CTFE.

## Risks
Pointer casts are a major soundness boundary, especially exposed provenance and fat-to-thin metadata dropping. Float-to-int casts intentionally use saturating apfloat conversions matching Rust semantics. Transmute checks only size equality before `copy_op_allow_transmute`, so validity is enforced elsewhere. Unsizing must match codegen metadata/vtable behavior and contains assertions for trait upcast vtable slots and prefix cases.

## Test/Build Signals
Signals include interpreter tests for numeric casts including NaN/float widths, pointer-to-pointer and pointer-int casts, provenance exposure policy, fn/closure pointer reification, transmute size mismatch UB, array-to-slice unsizing, dyn trait coercions/upcasts, and struct wrapper unsizing. Build drift is likely if `CastKind`, `PointerCoercion`, or vtable APIs change.
