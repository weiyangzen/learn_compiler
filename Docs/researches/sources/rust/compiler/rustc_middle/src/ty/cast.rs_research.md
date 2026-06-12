# Research: sources/rust/compiler/rustc_middle/src/ty/cast.rs

## Purpose

`ty/cast.rs` defines shared helpers for classifying explicit non-coercion casts and mapping type-level cast categories into MIR cast kinds. It is used by type checking and code generation/lowering.

## Important APIs/Data Structures

`IntTy` groups integer-like source/result types: unsigned integers, signed integers, C-like enums, bool, and char. `CastTy<'tcx>` classifies castable types as integer-like, float, fn pointer, or raw pointer with mutability. `CastKind` records higher-level cast categories from RFC 401. `CastTy::from_ty` classifies a `Ty`. `mir_cast_kind` maps source and target `Ty` values to `mir::CastKind`.

## Control Flow

`CastTy::from_ty` matches type kinds, accepting bool, char, integer and float types, integer/float inference variables, payload-free enums, raw pointers, and function pointers. `mir_cast_kind` classifies both source and target, then maps pointer-to-int to pointer provenance exposure, int-to-pointer to exposed-provenance construction, int/float conversions to numeric MIR casts, fn pointer to pointer, and pointer-to-pointer. Any non-castable pair triggers a compiler bug.

## Dependencies

The file depends on MIR cast kinds and core type kinds from `ty`, including ADT enum payload checks and raw pointer mutability wrappers.

## Integration Points

HIR cast checking decides whether a cast is legal and records enough information for MIR lowering. MIR construction calls `mir_cast_kind` to produce the correct MIR-level representation, especially for pointer provenance-sensitive casts.

## Risks

This helper assumes legality has already been checked; invalid pairs panic. Payload-free enum detection must match language rules for enum casts. Pointer provenance distinctions must stay aligned with MIR semantics and interpreter/codegen expectations.

## Test/Build Signals

Build signals include MIR lowering compiling for casts. Test signals should include int/float casts, bool/char casts, C-like enum casts, fn pointer casts, raw pointer casts, pointer-address casts, array pointer casts handled elsewhere, inference-variable cast paths, and invalid cast diagnostics that occur before `mir_cast_kind`.
