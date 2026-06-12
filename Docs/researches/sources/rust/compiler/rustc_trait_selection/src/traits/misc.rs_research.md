# Research: sources/rust/compiler/rustc_trait_selection/src/traits/misc.rs

## Purpose

This file contains small trait-system utilities for validating manual implementations of special traits, chiefly `Copy` and `ConstParamTy`, by checking type shape, field obligations, region constraints, destructors, unsafe fields, feature gates, and non-exhaustive variants.

## Important APIs/data structures

- `CopyImplementationError` describes why a type cannot implement `Copy`: bad fields, not an ADT/builtin, destructor, or unsafe fields for safe impls.
- `ConstParamTyImplementationError` describes invalid `ConstParamTy` implementations: required unstable feature, invalid inner builtin type, bad ADT fields, invalid type shape, or non-exhaustive variants.
- `InfringingFieldsReason` distinguishes fulfillment failures from region-resolution failures.
- `type_allowed_to_implement_copy` validates `Copy`.
- `type_allowed_to_implement_const_param_ty` validates `ConstParamTy`.
- `all_fields_implement_trait` is the shared per-field checker for ADTs.

## Control flow

`type_allowed_to_implement_copy` accepts primitive/builtin shapes with library-provided impls, requires ADTs otherwise, checks all fields against the `Copy` lang item, rejects destructors, and rejects safe impls for types with unsafe fields.

`type_allowed_to_implement_const_param_ty` accepts integer/bool/char builtins, handles slices/str/shared references behind the `unsized_const_params` feature, recurses into arrays and tuples, and handles structs/enums by checking non-exhaustive variants when `adt_const_params` is absent and then requiring all fields to implement `ConstParamTy`. For builtin inner types it creates a fresh inference/obligation context per inner type, optionally checks an `UnstableFeature` obligation, registers the trait bound, evaluates obligations, and resolves regions under the assumption that the self type is well formed.

`all_fields_implement_trait` iterates all variants and fields. Each field gets a fresh inference context and diagnostic obligation context. The field type is normalized with a carefully chosen cause span, normalization failures create delayed bugs rather than duplicate user-facing errors, then the required lang-item trait bound is registered and evaluated. Region resolution runs per field with the self type as an assumed well-formed type.

## Dependencies

The file depends on lang items, HIR spans and attributes, `TyCtxt` type/ADT inspection, inference contexts, `ObligationCtxt`, region resolution, and generic normalization. It uses `sym::unsized_const_params` for feature-bound checking.

## Integration points

These helpers are called by trait impl checking and diagnostics when validating or suggesting special trait implementations. They reuse the shared obligation engine from `engine.rs` and fulfillment errors from `mod.rs`, and their error enums are expected to be interpreted by higher-level error reporting.

## Risks

Per-field fresh contexts improve diagnostics but make behavior sensitive to normalization and region assumptions. Delayed bugs on normalization failure must not mask real compiler bugs or duplicate earlier diagnostics. Feature-gated unsized const parameter support and non-exhaustive ADT rules are evolving areas. The `InfrigingFields` spelling is part of the current API shape and should not be casually changed without updating consumers.

## Test/build signals

Useful tests cover manual `Copy` impls for ADTs, destructors, unsafe fields, arrays/references/primitives, `ConstParamTy` for builtins, tuples, arrays, structs/enums, non-exhaustive variants, unsized const parameter feature gates, and region failures in field bounds.
