# Research: sources/rust/src/librustdoc/doctest/make.rs

## Purpose
This file transforms raw doctest code blocks into compilable Rust source. It parses snippets, classifies crate-level attributes, extern crates, main functions, macro definitions, allocator attributes, and ordinary code, then generates either wrapped standalone test source or merge-friendly builder data.

## Important APIs/data structures
- `BuildDocTestBuilder` is a fluent builder over source text, crate name, edition, merge policy, test id, lang-string metadata, span, and global crate attributes.
- `DocTestBuilder` stores parsed properties needed to generate code: color support, crate attrs, extern-crate section, main detection, merge eligibility, invalid AST state, and test id.
- `WrapperInfo` describes generated `main` wrapper prefix/suffix and whether it returns `Result`.
- `DocTestWrapResult` is either `Valid { crate_level_code, wrapper, code }` or `SyntaxError(original_source)`.
- `parse_source` is the parser/classifier used by `build`.

## Control flow
`BuildDocTestBuilder::build` runs `parse_source` inside a rustc session for the target edition and catches fatal errors. On parse failure it returns an invalid non-mergeable builder. On success it decides merge eligibility from command-line merge mode, language attributes (`compile_fail`, `test_harness`, `standalone_crate`), and heuristics such as global allocator, crate attrs, or `$crate` macro use. `generate_unique_doctest` then emits default `#![allow(unused)]` unless overridden, applies `#![doc(test(attr(...)))]` attributes, moves crate attrs/extern crates before generated code, injects `extern crate r#crate_name` when needed, and optionally wraps code in a generated `fn main`.

## Dependencies
The file depends on rustc parser/session/span/AST APIs, rustdoc `MergeDoctests`, `GlobalTestOptions`, markdown `LangString`, display `Joined`, diagnostics/color helpers, and token inspection for macro-main heuristics.

## Integration points
`doctest.rs` uses the builder for both standalone tests and mergeable grouping. `runner.rs` consumes parsed builder fields for merged doctest bundles. `extracted.rs` uses the same wrapping logic to serialize generated doctest code. `doctest/tests.rs` provides focused coverage for wrapper generation and extraction fields.

## Risks
The parser intentionally wraps snippets in `fn f(){...}` to classify fragments, so span math and source slicing must stay exact. Main detection inside macro invocations is a compatibility heuristic and can be imprecise. Crate injection uses text containment for the crate name, which is conservative but not a semantic parse. Merge eligibility is heuristic; false positives can break merged doctest compilation, while false negatives reduce performance.

## Test/build signals
`doctest/tests.rs` extensively tests main wrapping, crate injection, `no_crate_inject`, explicit extern crates, crate/global attributes, result-returning snippets, named wrappers, indent insertion, comments around attributes, inner attributes, syntax-error extraction, and extracted wrapper metadata.
