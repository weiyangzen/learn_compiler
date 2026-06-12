# Research: sources/rust/compiler/rustc_next_trait_solver/src/coherence.rs

## Purpose

`coherence.rs` implements new-solver coherence and orphan-check logic. It decides whether trait references are knowable in the current crate and whether a trait reference can be implemented by a local or remote crate under the orphan rules.

## Important APIs and Data Structures

- `InCrate` selects local or remote orphan-check mode.
- `OrphanCheckMode` distinguishes proper checking from backward-compatible projection coverage.
- `Conflict` reports upstream or downstream unknowability.
- `trait_ref_is_knowable()` determines whether all impls for a trait ref are known locally.
- `trait_ref_is_local_or_fundamental()` detects traits exempt from some future-compatibility concerns.
- `OrphanCheckErr` reports either non-local input types or uncovered type parameters.
- `UncoveredTyParams` carries the uncovered type and optional later local type.
- `orphan_check_trait_ref()` runs the visitor-based orphan algorithm.

## Control Flow

`trait_ref_is_knowable()` first asks whether a remote crate could implement the trait ref. If so, there is a downstream conflict. If the trait is local or fundamental, the ref is knowable. For remote non-fundamental traits, it then checks whether the local crate is allowed to be the owner; failure becomes an upstream conflict.

`orphan_check_trait_ref()` rejects trait refs with type parameters, then visits the trait ref in self-type-first order. The visitor normalizes each type lazily, records non-local types, exits successfully when it finds a local type through only fundamental wrappers, and reports uncovered inference/placeholder/bound variables in local mode. In remote mode, inference-like types are treated as potentially local to the remote crate.

## Dependencies

The file depends on `rustc_type_ir` type traversal, interner and inference-context traits, type flags, ADT fundamental/local queries, trait fundamental queries, and a caller-provided lazy normalization callback.

## Integration Points

Solver candidate assembly uses this module in coherence mode to add an ambiguous `CoherenceUnknowable` candidate when unknown impls may exist. Local impl validation and negative reasoning rely on the same orphan-check rules. The lazy normalization callback allows coherence to account for aliases without requiring eager global normalization.

## Risks

The orphan rules encode link-safety, negative reasoning, and upstream future compatibility; small changes can be unsound or breaking. The `Compat` mode intentionally treats some projection parameters as covered for backward compatibility and is documented as unsound. Opaque aliases are deliberately treated as non-local to preserve opacity. The visitor assumes the first type visited is the self type of a `TraitRef`.

## Test and Build Signals

Signals include orphan-check UI tests, coherence overlap tests, negative reasoning tests, projection/alias orphan tests, fundamental type coverage tests, opaque type coherence tests, and next-solver coherence mode tests where unknowable goals produce ambiguity rather than false success.
