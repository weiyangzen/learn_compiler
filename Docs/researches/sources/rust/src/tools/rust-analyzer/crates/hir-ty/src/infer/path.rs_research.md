# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/path.rs

## Purpose

This file resolves value paths in expressions and patterns and turns those resolutions into types. It handles locals, functions, constants, statics, struct and enum variant constructors, `Self` in impls, const generic parameters, type-relative paths, trait-associated items, inherent associated items, enum variants on known enum types, generic substitutions, and required generic obligations.

## Important APIs and Data Structures

- `infer_path` is the top-level path inference API, returning both `ValueNs` and the instantiated type.
- `resolve_value_path_inner` performs name/path resolution and handles type anchors, partially resolved paths, trait-relative paths, and type-relative associated items.
- `resolve_value_path` maps a resolved value namespace to either a non-generic type or a generic definition plus substitutions.
- `add_required_obligations_for_value_path` registers predicates required by the selected generic value definition.
- `resolve_trait_assoc_item`, `resolve_ty_assoc_item`, and `resolve_enum_variant_on_ty` resolve associated functions/constants and enum variants after the leading type/trait portion is known.
- `ValuePathResolution` distinguishes generic definitions from already-known non-generic types.

## Control Flow

`infer_path` first calls `resolve_value_path_inner` to resolve the syntactic path to a value namespace and optional `Self` substitutions. It then calls `resolve_value_path`. Non-generic values return directly with their type. Generic values have type variables inserted into substitutions, required predicates registered, and the value type instantiated and processed as a remote user-written type.

`resolve_value_path` handles each `ValueNs` case. Local bindings read their type from `result.type_of_binding`. `ImplSelf` resolves through the impl self type and only succeeds for struct ADTs. Const generic parameters return their const parameter type. Struct and enum variant constructors write variant resolutions. Statics skip binders because they are currently non-generic. Other generic value definitions derive substitutions from the path, merge any parent/self substitutions, and fill missing generic arguments with error arguments.

`resolve_value_path_inner` constructs an inference type-lowering context with access to placeholders and diagnostics. For type-anchored paths, it lowers the anchor type, lowers the relative path, processes the user-written type, and resolves the final associated item on that type. For ordinary paths, it asks the resolver for a value namespace. If the resolver returns a partial type namespace, it lowers the intermediate type or trait ref and then resolves the final segment as a trait or type associated item.

Associated item resolution either scans trait items directly for functions/constants or probes method resolution in path mode for type-associated functions/constants. Inherent impl items create fresh impl substitutions, equate the impl self type with the receiver type, and write associated-item resolution. Trait items fill the trait substitution with the receiver type as `Self`.

## Dependencies

This file depends on `hir_def` path and resolver APIs, signatures, lookups, generic definitions, type-lowering contexts, generic predicates, method resolution, next-solver types and obligations, and inference diagnostics. It also relies on inference result side tables for bindings, variants, associated item resolutions, type placeholders, and diagnostics.

## Integration Points

Expression inference calls this file for `Expr::Path`. Pattern inference calls it for constant and constructor path patterns. Record and tuple-struct pattern/expression code share variant resolution APIs outside this file, while this file writes variant and associated-item resolutions for path forms. The generic obligation registration feeds the same fulfillment context used by fallback and trait selection.

## Risks

Path resolution touches many language forms, so incorrect substitution assembly can produce wrong types even when name resolution succeeds. Type aliases leading to enum variants are handled specially to avoid relowering the previous segment as the enum; that path is easy to regress. Diagnostic suppression through `no_diagnostics` relies on explicitly forgetting diagnostics from the lowering context. Associated item probing must distinguish private matches from unresolved items to emit correct diagnostics while still returning a usable type where possible.

## Test and Build Signals

Tests should cover locals, functions, tuple/unit struct constructors, enum variants, associated constants/functions through traits and impls, type-anchored paths, partially resolved paths, type aliases to enums, `Self` constructors in impls, const generic parameters, static items, private associated items, unresolved associated items, and generic predicate registration. Build signals include stable path types, variant resolutions, associated resolutions, and expected diagnostics in expression and pattern inference tests.
