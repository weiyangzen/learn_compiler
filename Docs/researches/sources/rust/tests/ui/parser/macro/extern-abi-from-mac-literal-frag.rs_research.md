# Research: sources/rust/tests/ui/parser/macro/extern-abi-from-mac-literal-frag.rs

## Purpose
`extern-abi-from-mac-literal-frag.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/extern-abi-from-mac-literal-frag.rs`.

## Important APIs/Data Structures
- Macro definitions: abi_from_lit_frag, abi_from_expr_frag
- Function items: main, _import, _export
- Module declarations: rust, c, rust_expr, c_expr
- Type aliases or type-keyword positions: _PTR
- Attributes/crate directives: #![allow(clashing_extern_declarations)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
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
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- Compiletest directives: //@ check-pass
- No `//~` inline diagnostic annotations were found.
- The directives indicate the fixture is expected to pass at the requested compile stage.
