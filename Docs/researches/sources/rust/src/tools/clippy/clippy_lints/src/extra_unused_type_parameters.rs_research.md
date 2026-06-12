# Research: sources/rust/src/tools/clippy/clippy_lints/src/extra_unused_type_parameters.rs

## Purpose
Implements `EXTRA_UNUSED_TYPE_PARAMETERS`, a complexity lint for function or inherent-method type parameters that are declared but not used in the signature/body in a way that supports inference.

## Important APIs/Data Structures
`ExtraUnusedTypeParameters` stores `avoid_breaking_exported_api`. `TypeWalker` tracks candidate type params, inline bound spans, where-clause bound params, and generics metadata.

## Control Flow
Function and inherent impl-item hooks skip empty bodies, exported APIs when configured, macros, proc macros, and trait methods. `TypeWalker` starts with non-synthetic type params, removes params seen in types, records bounds, treats non-public trait bounds conservatively, then emits either a multipart removal suggestion or help when where-clause bounds make removal unsafe.

## Dependencies
Uses rustc HIR visitors with `OnlyBodies`, generic predicates, effective visibility, proc-macro detection, `trait_ref_of_method`, and Clippy diagnostics.

## Integration Points
Runs as a late lint over item and impl-item HIR. It integrates with public API policy through configuration.

## Risks
Removing type parameters can break public API or leave invalid where clauses, so the lint suppresses or downgrades suggestions in those cases. Bound span calculation is sensitive to generic syntax layout.

## Test/Build Signals
Tests should include unused and used generic params, inline bounds, where bounds, public/private functions, inherent versus trait methods, empty bodies, proc macros, synthetic impl Trait params, and multipart suggestion spans.
