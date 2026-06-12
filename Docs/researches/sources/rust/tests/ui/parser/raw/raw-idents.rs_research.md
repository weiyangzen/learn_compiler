# Research: sources/rust/tests/ui/parser/raw/raw-idents.rs

## Purpose
`raw-idents.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/raw/raw-idents.rs`.

## Important APIs/Data Structures
- Macro definitions: tests
- Function items: expr, pat_const, pat_binding
- Struct declarations or struct-like syntax: A
- Enum declarations or enum-like syntax: B
- Trait declarations or trait-like syntax: Tr
- `impl` occurrences: 3
- Module declarations: const_item, static_item, fn_item, mod_and_use_item, ty_alias_item, struct_item, enum_item, union_item
- Use paths: a `tt` fragment to avoid confusing; super::$kw
- Attributes/crate directives: 
#![crate_type = "lib"]; #![allow(dead_code, nonstandard_style)];                 #[cfg(false)];                     #[forbid(unreachable_patterns)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The crate is parsed as a library-style test, so top-level items are the primary flow.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- No inline diagnostic anchors are present; pass/fail behavior is inferred from compiletest directives and filename.

## Dependencies
- Crate-level `crate_type` attribute changes the test crate shape, usually to avoid requiring `main`.
- External crates declared: present but not named by simple extraction.
- May trigger module-file lookup or inline module parsing depending on the module form.
- Depends on built-in `macro_rules!` parsing before later expansion/recovery phases.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.
- Macro parsing integration covers token-tree collection before or during parser recovery.
- Module-loading integration may involve source file resolution in addition to syntax parsing.

## Risks
- Because this fixture has few or no inline errors, its intent can be easy to weaken accidentally during parser refactors.
- Raw literal tests are sensitive to lexer delimiter accounting and EOF handling.

## Test/Build Signals
- Compiletest directives: //@ check-pass; //@ revisions:e2015 e2018 e2021 e2024; //@[e2015] edition:2015; //@[e2018] edition:2018; //@[e2021] edition:2021; //@[e2024] edition:2024
- No `//~` inline diagnostic annotations were found.
- The directives indicate the fixture is expected to pass at the requested compile stage.
