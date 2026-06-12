# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/pat.rs

## Purpose

This file implements pattern type inference. It checks patterns against expected scrutinee types, applies match ergonomics, records binding types and binding modes, resolves constructor and constant paths, handles tuple/record/slice/range/ref/deref/box patterns, and registers trait obligations needed by deref patterns. It is the pattern counterpart to expression inference and is called by let statements, let expressions, match arms, parameters, and destructuring assignments.

## Important APIs and Data Structures

- `PatOrigin` identifies the pattern context: let expression, let statement, parameter, match arm, or destructuring assignment.
- `PatInfo` carries the current default binding mode, maximum allowed reference mutability, and origin.
- `AdjustMode` and `PeelKind` determine whether expected reference or smart-pointer layers should be peeled before matching the pattern.
- `MutblCap` tracks restrictions on `ref mut` bindings behind shared references.
- `InheritedRefMatchRule` models edition/feature-dependent RFC 3627 reference-pattern behavior.
- `ResolvedPat` and `ResolvedPatKind` cache path/constructor resolution so adjustment mode and final checking use the same resolution.
- `infer_top_pat`, `infer_pat`, and `infer_pat_inner` are the core entry points and dispatcher.

## Control Flow

`infer_top_pat` initializes `PatInfo` with by-value binding and mutable access allowed, then calls `infer_pat`. `infer_pat` resolves path-like patterns up front, calculates the adjustment mode, calls `infer_pat_inner`, writes the pattern type, and if overloaded deref adjustments were inserted, checks whether `DerefMut` obligations are also needed because the pattern contains `ref mut`.

`infer_pat_inner` first structurally resolves the expected type when peeling is active. It then repeatedly peels reference types for default binding modes, recording builtin pattern adjustments and updating binding mode with `adjust_pat_info`. If the `deref_patterns` feature is active and the scrutinee looks like a smart pointer, it inserts overloaded deref pattern adjustments and recurses on the projected target type. After adjustment, the main pattern match handles each pattern form.

Bindings compute a final `BindingMode` from user annotations and current default binding mode, store it in `result.binding_modes`, create reference types for `ref` bindings, write or equate binding types across alternatives, and infer optional subpatterns. Constructor patterns resolve variants, equate pattern type with expected type, and infer subpatterns against field types. Record patterns also check duplicate, missing, private, and nonexistent fields. Tuple and tuple struct patterns support `..` by adjusted enumeration.

Literal, const, and range patterns infer embedded expressions unadjusted, then relate them to the expected type with subtyping or equality. Ref patterns implement edition- and feature-gated inherited-reference behavior, reset or preserve default binding modes, and may skip reference patterns in result side tables. Slice patterns distinguish arrays and slices, infer array length when safe for irrefutable contexts, check fixed and variable-length patterns, and infer each element pattern.

Explicit deref patterns register `DerefPure`, use `<T as Deref>::Target`, and add `DerefMut` obligations if inner pattern binding modes require mutable deref.

## Dependencies

The file depends on HIR pattern and expression definitions, path resolution through `infer_path` and `resolve_variant`, variant field metadata, binding/result side tables, feature flags, edition data, next-solver types and obligations, constant evaluation for array lengths, and expression inference for literal/const/destructuring expression patterns. It also uses utility iteration for patterns with `..`.

## Integration Points

Expression inference calls into this file for let/match/assignment contexts. Path resolution is shared with `path.rs`. The mutability pass later consumes `binding_modes` and `pat_has_ref_mut_binding` to decide whether deref/index operations need mutable variants. Pattern adjustments are consumed by later lowering and closure upvar analysis. Diagnostics are pushed for tuple struct arity, array/slice mismatch, duplicate/no-such/private fields, and other pattern typing errors.

## Risks

Pattern inference is heavily compatibility- and edition-sensitive. Small changes to peeling, default binding mode, or inherited reference rules can alter many match ergonomics cases. The `deref_patterns` feature adds smart-pointer peeling and trait obligations, with recursion-limit handling to avoid infinite `Deref<Target = Self>` loops. Some diagnostics are marked FIXME, so errors may currently be represented by error types rather than precise messages. Binding-mode state must remain consistent across or-pattern alternatives and destructuring assignment, where default binding modes are disabled.

## Test and Build Signals

High-value tests cover match ergonomics, `ref`/`ref mut`, or-pattern binding consistency, tuple and tuple struct arity, record field visibility and duplicates, slice/array patterns with and without `..`, range patterns, string and byte-string literals, const patterns, destructuring assignment targets, explicit deref patterns, smart-pointer deref patterns, and edition/feature combinations for RFC 3627 behavior. Build signals include successful `hir-ty` compilation and stable pattern type, binding type, binding mode, and pattern adjustment side tables.
