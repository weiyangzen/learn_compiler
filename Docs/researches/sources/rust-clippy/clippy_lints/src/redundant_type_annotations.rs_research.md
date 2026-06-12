# Research: sources/rust-clippy/clippy_lints/src/redundant_type_annotations.rs

## Purpose
This file implements `REDUNDANT_TYPE_ANNOTATIONS`, a restriction lint for local type annotations that can be inferred from the initializer.

## Important APIs/Data Structures
Helpers include `is_same_type`, `func_hir_id_to_func_ty`, `func_ty_to_return_type`, `extract_fn_ty`, `is_redundant_in_func_call`, and `extract_primty`. The lint compares annotation paths against function return types, method return types, primitive paths, and literal kinds.

## Control Flow
`check_local` runs for local lets with both annotation and initializer, skipping macro expansions and contexts where the lint is allowed. It handles function calls, method calls with optional ref peeling, path initializers like `u32::MAX`, and literals. String, byte, char, bool, C string, suffixed numeric literals, and some byte-string array refs are considered redundant.

## Dependencies
It uses rustc HIR type and expression kinds, typeck results, `DefKind`, literal kinds, primitive symbols, diagnostic type access, and `is_lint_allowed`.

## Integration Points
The lint is standalone and intentionally limited to simple, non-generic cases. It reports only a lint, not a replacement suggestion.

## Risks
The lint has explicit limitations around generics, complex types, and references from non-method calls. Over-aggressive inference assumptions could reduce readability or change coercion behavior, so the implementation only handles narrow cases.

## Test/Build Signals
Tests should cover constructors, free functions, associated functions, methods returning refs, primitive constants, literals with and without suffixes, byte strings as arrays versus slices, generic types, and macro expansions. Build risks include typeck APIs and literal enum changes.
