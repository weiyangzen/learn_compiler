# Research: sources/rust/tests/ui/parser/keyword-union-as-identifier.rs

## Purpose
`keyword-union-as-identifier.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/keyword-union-as-identifier.rs`.

## Important APIs/Data Structures
- Macro definitions: ty
- Function items: union, bar, main
- Struct declarations or struct-like syntax: Bar, union
- Trait declarations or trait-like syntax: Foo, Bar, union
- `impl` occurrences: 6
- Module declarations: union, struct_union, union_union, trait_union
- Const items/usages: union
- Static items/usages: union
- Type aliases or type-keyword positions: union
- Attributes/crate directives: 
#![allow(non_camel_case_types)]; #![allow(non_upper_case_globals)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- No inline diagnostic anchors are present; pass/fail behavior is inferred from compiletest directives and filename.

## Dependencies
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
- Keyword tests are sensitive to edition and reserved-word category changes.

## Test/Build Signals
- Compiletest directives: //@ check-pass
- No `//~` inline diagnostic annotations were found.
- The directives indicate the fixture is expected to pass at the requested compile stage.
