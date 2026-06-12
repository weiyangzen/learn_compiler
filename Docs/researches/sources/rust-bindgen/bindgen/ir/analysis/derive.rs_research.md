# Research: sources/rust-bindgen/bindgen/ir/analysis/derive.rs

## Purpose

This file implements the fix-point analysis that determines whether bindgen can derive Rust traits for each IR item. It handles `Copy`, `Debug`, `Default`, `Hash`, and combined `PartialEq`/`PartialOrd`, accounting for Rust language limits, bindgen options, opaque/blocklisted types, arrays, unions, function pointers, destructors, vtables, and template relationships.

## Important APIs/Data Structures

- `DeriveTrait` identifies the trait family being analyzed and owns per-trait policy helpers such as `can_derive_union`, `can_derive_pointer`, and `can_derive_simple`.
- `CannotDerive<'ctx>` implements `MonotoneFramework` and stores `can_derive: HashMap<ItemId, CanDerive>` plus reverse dependencies.
- `EdgePredicate` and `consider_edge_default` define which IR edges can affect derivability.
- `as_cannot_derive_set` converts the detailed `HashMap<ItemId, CanDerive>` result into a set of items that are not plain derivable.

## Control Flow

The analysis starts with the transitive closure of allowlisted items so blocklisted-but-reachable types can still influence codegen decisions. `constrain` resolves each item and either delegates to `constrain_type` for types or joins relevant successor answers for non-type items. `insert` stores only non-`Yes` answers and monotonically upgrades from weaker to stronger non-derivable states.

`constrain_type` first handles blocklisted items, explicit `no_*` rules, and opaque layout cases. Simple scalar/reference/objective-C kinds are answered by policy helpers. Arrays and vectors inspect their element results and Rust array limits. Compound types check forward declarations, destructors, Rust-union restrictions, vtables, oversized bitfield units, and then join field/base/template dependencies. Type references, aliases, block pointers, and template instantiations use trait-specific edge predicates.

## Dependencies

The analysis depends on `BindgenContext`, `ItemId`, `Item`, `Type`, `TypeKind`, `Layout`, `CompKind`, `TemplateParameters`, traversal `Trace`/`EdgeKind`, `HasVtable`, `FunctionSig`, `CanDerive`, and `RUST_DERIVE_IN_ARRAY_LIMIT`. It also queries destructor results through `ctx.lookup_has_destructor`.

## Integration Points

The output feeds later codegen and trait-implementation decisions, including whether to emit `#[derive(...)]`, manual implementations, or omit traits. It is coupled to bindgen options like untagged unions, allowlist/blocklist settings, and per-name trait exclusions. It also consumes results from `has_destructor` and `has_vtable`, so those analyses must be available before derivability decisions are used.

## Risks

- Incorrect edge filtering can miss a dependency and leave a type derivable when a field or template argument cannot derive.
- `PartialEqOrPartialOrd` is intentionally conservative and uses broader edge consideration than the other traits.
- Large arrays and padding are conservative for `Default`, producing `Manually` when layout alignment could force generated padding arrays beyond Rust's derive limit.
- Rust unions with templates are rejected for derivation because of Rust issue 36640; relaxing this would require target-aware validation.

## Test/Build Signals

There are no direct unit tests in this file. Coverage is expected through bindgen integration tests that compare generated derives for structs, unions, arrays, function pointers, templates, opaque/blocklisted types, vtables, and destructors. A focused build signal is running the bindgen crate tests after changing trait policy or edge predicates.
