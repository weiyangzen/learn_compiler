# Research: sources/rust/tests/ui/parser/stripped-nested-outline-mod-pass.rs

## Purpose
This parser UI test verifies that nested outline modules behind `#[cfg(false)]` are stripped before the compiler attempts to parse missing module files. It protects the expansion-driven parsing behavior for conditional compilation.

## Important APIs/Data Structures
The file contains `fn main() {}` plus a disabled inline module tree `foo::bar` with `mod baz;`. The important construct is the outline module declaration inside a cfg-disabled parent module.

## Control Flow
The crate parses the root, sees `#[cfg(false)] mod foo { ... }`, and conditional compilation removes that module body from further processing. Because `foo` is stripped, the nested `mod baz;` declaration should never trigger file loading or parsing.

## Dependencies
There are no external code dependencies. The test depends on the compiler's cfg stripping and module expansion order.

## Integration Points
The `//@ check-pass` directive tells the UI harness the file should compile successfully. It integrates with module resolution tests by ensuring cfg-disabled outline modules do not require corresponding source files.

## Risks
If expansion order changes so nested module declarations are resolved before cfg stripping, this test could regress into a missing-file or parse error. It also guards against over-eager recursive module parsing in disabled code.

## Test/Build Signals
The expected signal is a clean `check-pass`. Any error mentioning `baz`, missing files, or disabled nested modules indicates a parser/module expansion regression.
