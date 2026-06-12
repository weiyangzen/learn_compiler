# Research: sources/rust/compiler/rustc_parse_format/Cargo.toml

## Purpose
This manifest defines the `rustc_parse_format` crate. The crate is a compiler support crate for parsing Rust format strings, inline assembly templates, and diagnostic format strings.

## Important APIs/Data Structures
- Package metadata declares `name = "rustc_parse_format"`, `version = "0.0.0"`, and `edition = "2024"`.
- Runtime dependencies are `rustc-literal-escaper` and local `rustc_lexer`.
- A 64-bit-only dev dependency on local `rustc_index` is used with `default-features = false`.
- Tidy comments mark dependency sections as alphabetically checked.

## Control Flow
The manifest has no executable control flow. Cargo uses it to resolve the crate graph: normal builds pull in literal unescaping and lexer support, while 64-bit test builds can also compile tests that use `rustc_index` facilities.

## Dependencies
`rustc-literal-escaper` supports mapping escaped source snippets back to unescaped format-string input. `rustc_lexer` supplies identifier classification used by the format parser. The conditional `rustc_index` dev dependency supports size assertions in tests on 64-bit targets.

## Integration Points
The manifest makes `rustc_parse_format` available as a standalone compiler crate. The 2024 edition setting affects language features available to the implementation, and the dependency list mirrors APIs used by `src/lib.rs` and `src/tests.rs`.

## Risks
The crate denies unstable features in code, so adding dependencies that require unstable compiler features would conflict with its stable-build intent. The target-specific dev dependency means some test-only assertions are not compiled on non-64-bit platforms. Dependency ordering is tidy-sensitive.

## Test/Build Signals
Successful `cargo check` or compiler workspace builds confirm dependency resolution. Test builds on 64-bit targets should also resolve `rustc_index` for the static size assertion in the crate tests.
