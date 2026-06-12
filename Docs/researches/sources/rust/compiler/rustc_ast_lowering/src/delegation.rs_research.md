# Research: sources/rust/compiler/rustc_ast_lowering/src/delegation.rs

## Purpose
This file lowers function delegation items into synthetic HIR functions. Delegation reuses a callee signature by creating inferred delegation parameter/output types and a generated body that forwards arguments, optionally transforming the receiver through a target expression block.

## Important APIs/Data Structures
- `DelegationResults` returns the generated body id, function signature, identifier, and generics.
- `LoweringContext::lower_delegation` is the main entry point.
- `AttrAdditionInfo` and `AttrAdditionKind` describe automatic or inherited attributes added to the generated item.
- `ATTRS_ADDITIONS` currently handles inherited `#[must_use]` and default inline hints.
- `get_sig_id` resolves the source signature, following chains of local delegations and detecting cycles.
- `lower_delegation_decl` creates `hir::TyKind::InferDelegation` input/output types.
- `lower_delegation_body` generates parameters, forwarding arguments, optional target expression handling, and final call body.
- `SelfResolver` rewrites resolved `self` references in the target block to the generated first parameter.

## Control Flow
`lower_delegation` obtains resolver-provided delegation information for the current owner, resolves the signature id, adds inherited/default attrs, determines method-ness and parameter count, generates delegation generics, lowers the synthetic body, declaration, signature, identifier, and HIR generics. Body lowering creates synthetic parameters named `self` for method receiver position or `argN` otherwise. If a target block is present for the first argument, `SelfResolver` patches `self` path ids before lowering the target expression; remaining args are generated as local path expressions. `finalize_body_lowering` prefers a HIR `MethodCall` when possible to preserve autoref/autoderef behavior; otherwise it lowers a callee path, propagates generic args into parent/child path segments, records self type information, and emits a normal call.

## Dependencies
The module depends on AST delegation structures and visitor support, HIR function/body/path/generic types, `rustc_middle` type context queries, resolver extension APIs, delegation generic generation in the sibling `generics` module, diagnostics for unresolved/cyclic delegation, and `smallvec`/`FxHashSet`.

## Integration Points
Item lowering invokes this for delegation syntax. HIR type lowering later interprets `InferDelegation` to inherit parameter and output types from `sig_id`. Resolver data supplies the early-resolved path node. Method-call generation integrates with later type checking to get receiver coercions. Attribute storage on `PARENT_ID` merges generated attributes into the lowered item.

## Risks
Signature resolution can chain through delegations, so cycle detection and unresolved-callee diagnostics are essential. Parameter count includes C variadics, while declaration inputs skip the variadic placeholder, matching regular lowering. Method-call fallback conditions are intentionally narrow because generic arguments and qself paths complicate propagation. `SelfResolver` mutates partial-resolution overrides, so wrong ids can mis-lower receiver expressions. The file depends on HIR type-lowering follow-up to make `InferDelegation` meaningful.

## Test/Build Signals
Delegation UI/lowering tests should cover free-function delegation, trait-method delegation, receiver target expressions, generic propagation, inherited attrs, C variadics, unresolved callees, and cycles. A full compiler build catches resolver, HIR, and type-context API drift.
