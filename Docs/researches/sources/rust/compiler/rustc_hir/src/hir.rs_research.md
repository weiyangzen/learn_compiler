# Research: sources/rust/compiler/rustc_hir/src/hir.rs

## Purpose

This file defines the bulk of rustc's High-level Intermediate Representation (HIR) node model. It is the central schema for lowered Rust programs after AST lowering and before later compiler phases such as type checking, linting, borrow checking, const checking, diagnostics, and metadata hashing. The file is intentionally large because it records item, type, expression, pattern, generic, lifetime, attribute, owner, and body shapes in one shared public API.

The file also encodes HIR invariants that downstream compiler code relies on: owner-local `HirId` layout, out-of-line body storage through `BodyId`, stable hashing exclusions for ephemeral ids, compact enum layout for common nodes, diagnostic span helpers, and layout compatibility between ambiguous and unambiguous type/const generic argument representations.

## Important APIs/Data Structures

- `Lifetime`, `LifetimeKind`, `LifetimeSource`, and `LifetimeSyntax` model semantic and syntactic lifetime information. `Lifetime::new`, `is_elided`, `is_anonymous`, `is_implicit`, `is_static`, and `suggestion` are used by lowering and diagnostics to preserve where lifetimes came from and how fixes should be inserted.
- `Path`, `UsePath`, `PathSegment`, `GenericArg`, `GenericArgs`, `GenericBound`, `GenericParam`, `Generics`, and `WherePredicate` model names, generic arguments, bounds, parameters, and where clauses. Helper methods expose counts, spans for suggestions/removals, generic lookup, parenthesized `Fn(...) -> ...` sugar, and predicate membership.
- `ConstArg`, `ConstArgKind`, `ConstItemRhs`, `InferArg`, `AmbigArg`, `Ty`, and `TyKind` form the type-system-facing representation for type and const generic arguments. The `Unambig` generic parameter distinguishes positions where `_` inference is allowed from ambiguous positions; `as_unambig_ty`, `try_as_ambig_ty`, `as_unambig_ct`, and `try_as_ambig_ct` perform layout-compatible casts guarded by `repr(C)` and `repr(u8)`.
- `Attribute`, `AttrItem`, `AttrArgs`, `AttrPath`, `AttributeMap`, and `HashIgnoredAttrId` represent lowered attributes while forwarding much of the `rustc_ast::attr::AttributeExt` API. The stable hash deliberately ignores `AttrId` and selected span/id fields.
- `OwnerInfo`, `OwnerNodes`, `MaybeOwner`, `OwnerNode`, and `Node` are the main owner/node lookup abstractions. `OwnerNodes` stores an owner-local `IndexVec<ItemLocalId, ParentedNode<'tcx>>` plus local bodies; `OwnerNode` and `Node` offer typed accessors such as `fn_sig`, `fn_decl`, `body_id`, `generics`, `ty`, `ident`, `as_owner`, and `fn_kind`.
- `Block`, `Stmt`, `LetStmt`, `Body`, `Param`, `Expr`, `ExprKind`, `Pat`, `PatKind`, `TyPat`, and related field/arm structs model executable HIR. Expression helpers include `precedence`, `is_place_expr`, `range_span`, `is_size_lit`, `peel_drop_temps`, `peel_blocks`, `peel_borrows`, `can_have_side_effects`, `is_approximately_pattern`, `equivalent_for_indexing`, and `method_ident`.
- `Item`, `ItemKind`, `TraitItem`, `TraitItemKind`, `ImplItem`, `ImplItemKind`, `ForeignItem`, `ForeignItemKind`, `Impl`, `TraitImplHeader`, `Variant`, `VariantData`, `FieldDef`, and id wrappers (`ItemId`, `TraitItemId`, `ImplItemId`, `ForeignItemId`) represent item-like owners and nested item references.
- Function and coroutine support is captured by `FnSig`, `FnDecl`, `FnDeclFlags`, `FnHeader`, `FnRetTy`, `ImplicitSelfKind`, `IsAsync`, `Constness`, `Safety`, `HeaderSafety`, `Closure`, `ClosureKind`, `CoroutineKind`, `CoroutineSource`, and `CoroutineDesugaring`.
- Inline assembly is modeled by `InlineAsm` and `InlineAsmOperand`, including helper methods for register-bearing operands, clobbers, and labels.

## Control Flow

This file mostly defines data and local helpers rather than a top-level algorithm. Control flow appears in API methods that classify or traverse substructures.

Lifetime and diagnostic helpers branch on syntax/source pairs to compute valid replacement spans. Generic helpers scan parameter and predicate slices to find bounds, outlives predicates, insertion spans, and removal spans while preserving syntactic commas, angle brackets, and where-clause shape. Pattern helpers perform left-to-right recursive walks, optionally short-circuiting, and encode never-pattern/read semantics for later type behavior.

Expression helpers classify HIR expression kinds by precedence, place-ness, range desugaring, side effects, and diagnostic equivalence. Several helper loops peel wrapper expressions (`DropTemps`, blocks, borrows) to expose semantically relevant inner nodes.

Owner and node helpers use large matches to project common queries out of heterogeneous HIR nodes. For example, body lookup covers item bodies, trait/impl provided methods, constants, global asm fake bodies, closures, anonymous consts, and inline const blocks; function-kind lookup maps item functions, methods, and closures into `intravisit::FnKind`.

## Dependencies

The file depends on Rust compiler crates for core compiler concepts:

- `rustc_ast` for AST-level operators, literals, attributes, inline asm template data, trait object syntax, and recovered parse markers.
- `rustc_span` for `Span`, `Ident`, `Symbol`, `LocalDefId`, diagnostic spans, desugaring markers, and error guarantees.
- `rustc_data_structures` for `Fingerprint`, `SortedMap`, `Steal`, and `TaggedRef`.
- `rustc_index::IndexVec` for owner-local node storage.
- `rustc_macros` for `StableHash`, `Encodable`, and `Decodable`.
- `rustc_abi`, `rustc_target`, `smallvec`, `thin_vec`, and `tracing` for ABI, asm, compact collections, and debug tracing support.
- Local crate modules `attrs`, `def`, `def_id`, `hir_id`, `intravisit`, and `lints` for attribute kinds, resolution data, ids, visitor integration, and delayed lints.

The file is also directly linked to `intravisit.rs`: it imports `FnKind` and `VisitorExt`, and `Ty::find_self_aliases` constructs a local HIR visitor. `ConstItemRhs::span` depends on the `HirTyCtxt` abstraction from `intravisit`.

## Integration Points

HIR lowering constructs these nodes and fills owner maps, body maps, attributes, trait maps, and delayed lints. Later compiler phases consume this file's public types through HIR map queries, visitor walks, stable hashing, metadata encoding/decoding, diagnostics, and type checking.

The `Node` and `OwnerNode` APIs are the bridge from raw ids to typed HIR. Item-like ids intentionally point to HIR owners and bodies are stored out of line, so consumers must use `BodyId`, owner lookups, and `associated_body` rather than assuming nested ownership is inline.

`Ty` and `ConstArg` ambiguous/unambiguous conversions integrate with `intravisit::VisitorExt`, which treats visitors over unambiguous positions as ambiguous where possible and routes true inference placeholders through `visit_infer`.

Stable hashing annotations are integration contracts for incremental compilation and crate hashing. Many `hir_id` fields and local ids are ignored because identity is tracked structurally or through owner-local context rather than by hashing transient ids.

The `#[cfg(test)] mod tests;` module connects to `hir/tests.rs`, and `#[cfg(target_pointer_width = "64")] mod size_asserts` uses static size checks to guard memory-layout regressions in hot HIR node types.

## Risks

- Layout compatibility for `Ty<'hir, ()>` versus `Ty<'hir, AmbigArg>` and `ConstArg<'hir, ()>` versus `ConstArg<'hir, AmbigArg>` is safety-critical because the conversion APIs use pointer casts/transmute-like logic. Reordering variants, changing `repr`, or adding payloads can break assumptions.
- Pointer tagging for `TyKind::TraitObject` relies on `Lifetime` alignment. The explicit `#[repr(align(4))]` on `Lifetime` protects platforms with weaker default alignment; removing it can break builds or tagged pointer safety.
- Stable hash exclusions must stay intentional. Hashing unstable ids or failing to hash semantically relevant data can cause incorrect incremental recompilation behavior.
- Node and item matches are broad and must be updated when new HIR variants or fields are added. Missing updates can silently hide nodes from diagnostics or visitors unless destructuring forces a compile error.
- Many helper methods are used for diagnostics and source suggestions. Incorrect span arithmetic around generic parameter removal, where clauses, or implicit lifetimes can produce invalid machine-applicable suggestions.
- `Safety` defaults to `Unsafe` for metadata-compatibility reasons. Changing defaults or interpretation can affect downstream safety behavior.

## Test/Build Signals

- The embedded 64-bit `size_asserts` module is a build-time signal for accidental size regressions in common HIR node types such as `Expr`, `Ty`, `Item`, `Pat`, and `Generics`.
- `hir/tests.rs` covers ambiguous/unambiguous representation round-trips for selected `TyKind` and `ConstArgKind` variants, including trait object pointer tags.
- Successful compilation of `intravisit.rs` is also a signal because its `walk_*` functions destructure HIR structs/enums; field additions in this file force visitor updates.
- Risk-sensitive changes should run the `rustc_hir` crate tests or a compiler build that includes unit tests, because many invariants are checked through type layout, static assertions, and downstream compiler crates rather than through this file alone.
