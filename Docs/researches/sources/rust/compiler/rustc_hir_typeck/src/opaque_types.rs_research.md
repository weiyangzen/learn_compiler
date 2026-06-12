# Research: sources/rust/compiler/rustc_hir_typeck/src/opaque_types.rs

## Purpose

`opaque_types.rs` handles opaque type uses collected during HIR type checking, especially return-position `impl Trait` and related defining-use analysis. It computes definition-site hidden types from provisional opaque uses, uses defining uses to constrain all other uses of the same opaque, reports missing or non-defining uses when required, and detects late opaque uses introduced after the writeback-time check.

The implementation is specific to HIR typeck's next-generation opaque handling. It distinguishes an early non-reporting pass from the final reporting pass so fallback can influence whether an opaque hidden type is known enough to be accepted.

## Important APIs and Data Structures

- `FnCtxt::try_handle_opaque_type_uses_next` clones current opaque uses and calls the shared computation with `error_on_missing_defining_use = false`.
- `FnCtxt::handle_opaque_type_uses_next` clones current opaque uses, records the current opaque storage entry count for later writeback validation, and runs the shared computation with errors enabled.
- `FnCtxt::compute_definition_site_hidden_types` is the central algorithm. It resolves provisional uses, groups them by defining opaque item, finds a defining use, equates all uses with the instantiated hidden type, records `typeck_results.hidden_types`, and emits fallback errors when needed.
- `FnCtxt::consider_opaque_type_use` classifies a single use as defining, non-defining, unconstrained, or already error-tainted.
- `FnCtxt::detect_opaque_types_added_during_writeback` checks that no opaque type uses were added after the stored entry count and emits a delayed bug for unexpected cyclic additions.
- `UsageKind` records per-opaque classification: `None`, `NonDefiningUse`, `UnconstrainedHiddenType`, or `HasDefiningUse`.
- `UsageKind::merge` chooses which use to keep while scanning all provisional uses for one opaque definition.

## Control Flow

Both public entry points start by cloning `infcx` opaque storage. The early pass keeps the storage intact for use after fallback and suppresses missing-defining-use diagnostics. The final pass also records the opaque storage entry count in `checked_opaque_types_storage_entries`; that count is later used to detect new opaque uses during writeback.

`compute_definition_site_hidden_types` first resolves all cloned opaque keys and provisional hidden types as far as possible. It then requires analysis typing mode and iterates over the root's `defining_opaque_types_and_generators`, skipping closures and processing opaque type definitions. For each opaque definition, it scans all collected uses with the same `def_id` and merges their `UsageKind`. Scanning stops early once a defining use is found.

When a defining use exists, the computed definition-site hidden type is instantiated with each use's opaque arguments and equated against each provisional hidden type. The resulting definition-site hidden type is inserted into `typeck_results.hidden_types` for the opaque `def_id`. This insert is intentionally tolerant of previous inserts, because repeated calls should equate to the same hidden type rather than transition away from a defining use.

If errors are enabled and no defining use was found, the function reports according to the classification. `None` reports that the item does not constrain the opaque unless the context is already tainted. `NonDefiningUse` reports the same error with a representative non-defining use span. `UnconstrainedHiddenType` reports an inference failure using the first inference term in the hidden type, or the hidden type itself. The error hidden type is then recorded and the context is tainted.

`consider_opaque_type_use` first checks whether the opaque arguments satisfy defining-use requirements for HIR typeck. Tainted failures become error defining uses; other failures are recorded as non-defining uses. Hidden types containing non-region inference variables are classified as unconstrained rather than defining. Valid defining uses are deeply normalized, fulfillment errors are reported if normalization fails, and generic parameters are remapped from use-site parameters to declaration parameters before returning `HasDefiningUse`.

Finally, `detect_opaque_types_added_during_writeback` compares the saved storage count with the current storage. Any new opaque uses are treated as an internal consistency problem and reported as delayed bugs, then opaque storage is drained.

## Dependencies

The file depends on `rustc_middle::ty` opaque-type data structures: `OpaqueTypeKey`, `ProvisionalHiddenType`, `DefinitionSiteHiddenType`, `DefiningScopeKind`, and `Unnormalized`. It uses `rustc_trait_selection::opaque_types` for defining-use argument validation and item-does-not-constrain diagnostics, and `rustc_trait_selection::solve::deeply_normalize` for hidden-type normalization.

It relies on `FnCtxt` inference services for resolving variables, equality demands, normalization context, fulfillment diagnostics, error tainting, and access to `typeck_results`. It also depends on `TypingMode::Analysis` carrying `defining_opaque_types_and_generators`; other typing modes are considered unreachable for this pass.

## Integration Points

This file connects the inference context's provisional opaque type storage to `TypeckResults.hidden_types`, which later compiler stages use as the computed hidden type for opaque definitions. It is also tied to fallback: the non-reporting pass can run before all inference decisions are final, while the reporting pass runs once missing hidden types should be diagnosed.

The storage entry count in `TypeckRootCtxt.checked_opaque_types_storage_entries` links this file to writeback validation. `typeck_root_ctxt.rs` owns that cell, while this file writes and later consumes it.

Diagnostics integrate with the general typeck error context. Missing constraints use opaque-type-specific reporting; unconstrained hidden types use the same type-annotation-needed machinery as ordinary inference failures.

## Risks

The merge policy is subtle. Earlier non-defining uses are preferred so diagnostics point close to the first problem, while later unconstrained or defining uses can replace previous unconstrained uses because final return expressions are often the intended defining uses. Changing this ordering can make diagnostics worse or choose a less representative hidden type.

Hidden types with unresolved inference variables are intentionally not defining uses. Treating them as defining too early can freeze unconstrained inference variables into opaque hidden types; treating too many uses as unconstrained can reject valid code after fallback.

Normalization and generic remapping must occur in the right order. The hidden type is normalized before remapping generic parameters to declaration parameters. Mistakes can record a hidden type containing the wrong parameter universe, causing later ICEs or incorrect opaque identity.

The writeback detection path is defensive. If opaque uses can be added after the storage snapshot, silently ignoring them is considered dangerous. Changes to normalization or writeback ordering should preserve or update this guard.

## Test and Build Signals

Relevant tests are rustc UI cases for return-position `impl Trait`, non-defining opaque uses, unconstrained hidden type inference failures, recursive opaque uses, normalization failures inside opaque hidden types, and cases that become defining only after fallback.

Build signals include successful typeck of opaque-heavy crates, no delayed bugs from `detect_opaque_types_added_during_writeback`, and correct `hidden_types` entries in `TypeckResults`. Diagnostic tests should cover both "item does not constrain" and E0282-style inference failure paths.
