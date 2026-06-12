# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/opaques.rs

## Purpose

This file resolves hidden concrete types for opaque type uses encountered during HIR type checking. It scans uses of defining opaque types, identifies defining uses with fully concrete non-region information, normalizes and erases regions in the hidden type, and records the resulting hidden type in inference results. Non-defining or unconstrained uses are ignored or treated as fallback error cases.

## Important APIs and Data Structures

- `handle_opaque_type_uses` is the external entry point. It clones opaque type uses from the inference context and starts definition-site hidden type computation.
- `compute_definition_site_hidden_types` iterates defining opaque type IDs from the active `TypingMode::Analysis`.
- `consider_opaque_type_use` classifies and normalizes a single opaque use.
- `UsageKind` records the state for a given opaque: no use, non-defining use, unconstrained hidden type, or a valid defining use.
- The important next-solver types are `OpaqueTypeKey`, `OpaqueHiddenType`, `EarlyBinder`, `SolverDefId`, and `TypingMode`.

## Control Flow

`handle_opaque_type_uses` clones all opaque type uses from the inference table rather than moving them, because the next-generation trait solver may still need them for normalization. It passes them into `compute_definition_site_hidden_types`.

`compute_definition_site_hidden_types` first resolves inference variables in every opaque-use entry as far as possible. It then extracts the set of defining opaque types and generators from the analysis typing mode. For each interned opaque type definition, it scans the cloned uses with the same definition ID and merges their `UsageKind`. If it finds a valid defining use, it instantiates that hidden type for every use of the same opaque, equates those expected hidden types with the actual use hidden types, and writes `result.type_of_opaque`. If no defining use is found, it records the opaque type as an error type.

`consider_opaque_type_use` rejects hidden types that still contain non-region inference variables, returning `UnconstrainedHiddenType`. Otherwise it deeply normalizes the hidden type in the current parameter environment. Normalization failures become error types. Finally it erases regions with `fold_regions`, because the stored hidden type should not preserve inference-region details.

`UsageKind::merge` preserves the earliest non-defining use for diagnostics, prefers later unconstrained hidden types over earlier ones, and stops once a defining use has been found.

## Dependencies

This file depends on `InferenceContext`, the inference table's opaque type tracking, next-solver opaque and typing-mode APIs, region folding from `rustc_type_ir`, obligation causes, and the result side table `type_of_opaque`. It uses `self.types.types.error` for failed or absent hidden-type resolution.

## Integration Points

Opaque handling runs after expression and pattern inference has generated opaque uses and after fallback may have resolved variables enough to turn previously unconstrained uses into defining uses. It integrates with trait normalization through `deeply_normalize`, with equality constraints through `demand_eqtype_fixme_no_diag`, and with downstream consumers through `result.type_of_opaque`.

## Risks

The classification is intentionally conservative: hidden types with non-region inference variables are not defining uses. Running this too early can record an error where fallback would have produced a defining use. Running it too late can leave obligations unresolved for too long. Region erasure is necessary for storage, but changes around region handling could hide useful constraints. The comments and `#[expect(unused)]` marker show rustc parity is not complete, especially around non-defining-use diagnostics.

## Test and Build Signals

Useful tests include `impl Trait` return types, type aliases with `impl Trait`, recursive opaque uses, functions that only diverge, fallback interactions, normalization failures, multiple uses with the same opaque definition, and generic opaque instantiation. Build signals are successful trait-solver normalization and expected entries in `type_of_opaque` without spurious error types.
