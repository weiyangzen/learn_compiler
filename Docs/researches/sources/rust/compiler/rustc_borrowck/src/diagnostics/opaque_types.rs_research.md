# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/opaque_types.rs

## Purpose

`opaque_types.rs` reports deferred borrow-check errors involving opaque types and adds notes for Rust 2024 `impl Trait` lifetime overcapture. It explains invalid opaque type arguments, hidden-region mismatches, non-defining uses in defining scopes, and cases where a borrow error is caused by an `impl Trait` return capturing more lifetimes than expected.

## Important APIs and Data Structures

- `MirBorrowckCtxt::report_opaque_type_errors` consumes `DeferredOpaqueTypeError` values and emits or delays diagnostics.
- `MirBorrowckCtxt::note_due_to_edition_2024_opaque_capture_rules` inspects local MIR types and augments an existing borrowck diagnostic with a note and possible `use<...>` suggestion.
- `FindOpaqueRegion` is a `TypeVisitor` that finds an opaque return type whose captured lifetime has a region-constraint path to the active borrow region and records the call `Location`.
- `CheckExplicitRegionMentionAndCollectGenerics` walks opaque bounds to determine whether the offending lifetime is already explicitly mentioned and to collect lifetime/type/const parameters for precise capture suggestions.

## Control Flow

Deferred opaque errors are reported in a loop. Invalid args and lifetime mismatches delegate to existing error payloads. Unexpected hidden regions are first region-renamed through `RegionInferenceContext::name_regions_for_member_constraint`, then reported with `unexpected_hidden_region_diagnostic`; duplicate diagnostics with the same span/type/key are delayed as bugs. Non-defining uses are emitted as span errors. The first emitted guarantee taints both root and inference contexts.

The Rust 2024 note path scans every local declaration type for opaque types. `FindOpaqueRegion` looks for function-return opaques, skips bivariant and non-region args, finds a constraint path from the borrow region to a captured opaque region, and accepts only call-argument constraints that call the opaque-defining function at a single MIR location. The main method then skips opaques with explicit precise captures or bounds that already mention the offending region, points at the call terminator, and tries to add either the official `impl_trait_overcapture_suggestion` for local return-position impl Trait or a fallback `+ use<...>` help.

## Dependencies

The file depends on `DeferredOpaqueTypeError`, `RegionInferenceContext`, `BorrowData`, MIR `ConstraintCategory` and `Location`, type visitors and opaque aliases from `rustc_middle::ty`, HIR opaque origins, `unexpected_hidden_region_diagnostic`, and `impl_trait_overcapture_suggestion`. It also uses `Locations::Single` to connect region constraints back to a concrete call terminator.

## Integration Points

Opaque-type region errors are produced by region inference and type checking, then reported after borrow checking through `MirBorrowckCtxt`. The overcapture note integrates with ordinary borrow diagnostics by receiving a mutable `Diag` and adding contextual notes/suggestions rather than creating a separate primary error. Region naming is shared with the broader borrowck diagnostics machinery.

## Risks

The overcapture heuristic depends on local declaration types as a proxy for instantiated higher-ranked binders and can miss or over-associate cases. Constraint-path matching is intentionally narrow, requiring a single call location and matching defining function. Suggestions must avoid proposing `use<>` when explicit bounds already mention the lifetime, when captures are synthetic, or when precise captures already exist. Duplicate hidden-region suppression relies on the chosen `(span, named_ty, named_key)` key.

## Test and Build Signals

Signals include UI tests for deferred opaque errors, unexpected hidden regions without duplicate messages, non-defining opaque uses, Rust 2024 lifetime capture regressions, explicit `use<>` capture behavior, nested opaque bounds, and borrow errors involving RPIT calls. Build signals include successful type visitor compilation across current opaque alias representations and continued compatibility with `ConstraintCategory::CallArgument` and `Locations`.
