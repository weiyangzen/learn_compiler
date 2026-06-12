# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_type_annotations.rs

## Purpose
Implements `REDUNDANT_TYPE_ANNOTATIONS`, a restriction lint for local type annotations that repeat information available from initializer expressions.

## Important APIs/Data Structures
Helpers include `is_same_type`, `func_hir_id_to_func_ty`, `func_ty_to_return_type`, `extract_fn_ty`, `is_redundant_in_func_call`, and `extract_primty`. The lint supports primitives, non-generic ADTs, calls, method calls, paths, and literals.

## Control Flow
`check_local` requires a lint-allowed, non-expanded local with both type annotation and initializer. It then branches by initializer kind: function call, method call, path constant, or literal, and emits a simple diagnostic when the annotation is redundant.

## Dependencies
Uses rustc HIR, typeck results, `DefKind`, primitive literal kinds, `clippy_utils::is_lint_allowed`, and diagnostic emission.

## Integration Points
The lint is standalone and intentionally limited. It does not provide replacements, only reports redundant annotations.

## Risks
The file documents unsupported cases: generics, complex types, most refs, tuples, arrays, and non-primitive paths. There is a notable inverted-looking `!is_lint_allowed` condition that should be protected by tests if intentional.

## Test/Build Signals
Tests should cover function and associated function return types, method calls with refs, suffixed numeric literals, byte strings with array refs, primitive constants, unsupported generics/complex types, lint allow attributes, and macro spans.
