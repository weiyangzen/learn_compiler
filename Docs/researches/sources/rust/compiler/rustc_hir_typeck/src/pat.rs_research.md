# Research: sources/rust/compiler/rustc_hir_typeck/src/pat.rs

## Purpose

`pat.rs` implements pattern type checking for `FnCtxt`. It checks HIR patterns against an expected type, records pattern types and binding modes, applies match ergonomics, handles reference, pin, box, deref, slice, tuple, struct, tuple-struct, path, literal, range, guard, or-pattern, and binding patterns, and emits the diagnostics attached to invalid patterns.

The file is responsible for making pattern semantics line up with type inference and later lowering. It records pattern adjustments for implicit reference peeling, pin derefs, and overloaded deref patterns; writes field indices for struct patterns; registers trait bounds required by deref and pin ergonomics; and tracks Rust 2024 migration data for match ergonomics changes.

## Important APIs and Data Structures

- `FnCtxt::check_pat_top` is the external entry point. It builds `TopInfo` and initial `PatInfo`, then calls `check_pat`.
- `FnCtxt::check_pat` resolves path-like patterns when needed, computes the adjustment mode, checks the pattern, writes the pattern type, and registers `DerefMut` bounds for deref patterns containing mutable reference bindings.
- `FnCtxt::check_pat_inner` is the main recursive dispatcher over `PatKind`.
- `TopInfo` stores diagnostic context about the top-level expected type, scrutinee expression and span, and top-level pattern id.
- `PatInfo` carries the current default binding mode, pin and mutability caps, declaration origin, top-level diagnostic context, and pattern depth.
- `AdjustMode` and `PeelKind` decide whether the expected type should be peeled through references or smart pointers before matching.
- `MutblCap`, `PinnednessCap`, and `InheritedRefMatchRule` model match ergonomics restrictions for mutable and pinned references, including experimental RFC 3627 behavior.
- `ResolvedPat` and `ResolvedPatKind` cache path, struct, and tuple-struct resolution so path resolution is not repeated during recursive checking.

## Control Flow

`check_pat_top` starts checking with by-value default binding mode, no pin cap, mutable access allowed, and the expected type supplied by the caller. `check_pat` pre-resolves path, struct, or tuple-struct patterns because the path's meaning affects match-ergonomics peeling. It then calls `calc_adjust_mode`, checks the pattern, writes the resulting type, and performs delayed `DerefMut` registration for overloaded deref adjustments if the pattern has `ref mut` bindings.

`check_pat_inner` first resolves the expected type when peeling is possible. It then handles implicit adjustments before syntax-specific checking. If the expected type is a reference and the pattern permits default binding modes, it records a builtin deref pattern adjustment, updates the default binding mode with `adjust_pat_info`, and recurses on the referent type. If `pin_ergonomics` applies to pinned references, it validates pin-project eligibility for ADTs, updates pin-aware binding state, records a pin deref adjustment, and recurses. If `deref_patterns` applies to a smart pointer, it computes the `DerefPure` target type through `deref_pat_target`, records an overloaded deref adjustment, and recurses without changing the default binding mode.

After adjustments, each pattern form is checked directly. Wild, missing, error, and never patterns accept the expected type. Literal and path expression patterns compute their expression-like type and relate it to the expected type. Range patterns require numeric or char endpoints and equate endpoints to the expected type. Bindings compute their final binding mode from explicit modifiers and the default binding mode, register `Unpin` if needed, reject mutable borrows inside shared `&` patterns, write the binding mode, equate the local variable type, and recursively check `binding @ subpattern`.

Constructor-like patterns resolve their path to an ADT or variant and then check fields. Tuple-struct patterns check the constructor result type, validate arity and `..`, type-check each field pattern against instantiated field types, and report wrong-field-count diagnostics. Struct patterns equate the pattern type with the expected type, check named fields against a field map, detect duplicate and nonexistent fields, enforce `non_exhaustive`, reject invalid union patterns, report missing accessible fields, and handle tuple variants accidentally written as struct patterns.

Tuple patterns build a tuple type from fresh element variables, use expected length when `..` needs it, equate the tuple with the expected type, and type-check subpatterns with adjusted indices. Slice patterns resolve or infer array/slice shape, prefer arrays for irrefutable inference-only fixed patterns, compute element and rest-pattern types, and report fixed-length or non-array/slice errors. Reference patterns implement match-ergonomics rules, optionally consume inherited references, check against reference or pinned-reference types, and then check the inner pattern. Box and explicit deref patterns compute a dereferenced target and recurse.

## Dependencies

The file depends on HIR pattern syntax from `rustc_hir`, ADT and type infrastructure from `rustc_middle::ty`, field indices from `rustc_abi`, inference origins from `rustc_infer`, and trait obligation helpers from `rustc_trait_selection`. Diagnostics use `rustc_errors`, `rustc_session`, `rustc_span`, and local `errors`.

Local typeck dependencies include `FnCtxt` services for resolving paths, instantiating value paths, constructing local types, demanding equality/subtyping, structural resolution, normalization, registering trait bounds, recording typeck results, checking field stability, checking field visibility/suggestability, autoderef probing, and emitting migration data.

Language items are important for `Neg`, `Unpin`, `Pin`, `DerefPure`, `DerefTarget`, and `DerefMut`. Feature gates influence behavior for `deref_patterns`, `pin_ergonomics`, `ref_pat_eat_one_layer_2024`, `ref_pat_eat_one_layer_2024_structural`, and `mut_ref`.

## Integration Points

Pattern checking is used by let declarations, function parameters, match arms, let expressions, and other constructs that call `check_pat_top`. It writes pattern node types, pattern binding modes, pattern adjustments, skipped reference patterns, field indices, and Rust 2024 migration data into `TypeckResults`. Later THIR/MIR lowering, pattern usefulness checking, borrow checking, and migration lints consume that data.

The file integrates with expression typing for literal/path pattern expressions and guard conditions. It also integrates with trait solving through required bounds for negative literals, explicit and implicit deref patterns, mutable deref lowering, and pinned binding behavior.

Diagnostics are deeply integrated with source spans and top-level scrutinee context. Type mismatches use `ObligationCauseCode::Pattern` so diagnostics can point both to the pattern and to the expression whose type is being matched. Field, tuple, reference, slice, range, non-exhaustive, and Rust 2024 ergonomics diagnostics are mostly produced here.

## Risks

Match ergonomics are the highest-risk area. The file carries default binding mode, inherited reference behavior, pinnedness, mutability caps, edition behavior, and feature gates through recursive pattern checking. Small changes can alter binding types, accepted reference patterns, or migration diagnostics across editions.

Pattern adjustments must match later lowering. Builtin deref, pin deref, and overloaded deref adjustments are saved for THIR/MIR. Missing or extra adjustments can make later stages see the wrong place shape or require the wrong `Deref`/`DerefMut` behavior.

Constructor and field checking must leave complete metadata even on recoverable errors. Struct patterns rely on field indices, field stability checks, and inaccessible-field logic. Incorrect recovery can cascade into missing field indices or misleading duplicate/nonexistent-field diagnostics.

Slice and array inference is deliberately constrained. Inferring arrays from slice patterns is allowed only in irrefutable contexts to avoid hiding ambiguity. Relaxing this can accept ambiguous code; tightening it can break common `let [a, b] = ...` inference.

Reference and pinned-reference logic is especially sensitive to feature gates. `pin_ergonomics`, `deref_patterns`, and Rust 2024 reference-pattern experiments interact with `Unpin`, `DerefPure`, `DerefMut`, and binding-mode migration data. Changes need edition-specific tests.

## Test and Build Signals

Relevant tests include UI coverage for match ergonomics, binding modes, `ref`/`ref mut`, or-pattern binding consistency, range endpoint errors, literal and const patterns, tuple and tuple-struct arity, struct field diagnostics, non-exhaustive struct patterns, union patterns, box patterns, deref patterns, pin ergonomics, slice and array length errors, and Rust 2024 migration lints.

Build signals include successful `rustc_hir_typeck` compilation, no ICEs from missing pattern types or field indices, and stable THIR/MIR lowering of pattern adjustments. Diagnostic tests should exercise both valid pattern typing and failing cases that still need to type-check subpatterns enough to avoid follow-up noise.
