# Research: sources/rust/src/tools/lint-docs/src/lib.rs

## Purpose

Implements extraction, validation, example execution, and markdown generation for rustc lint documentation.

## Important APIs/Data Structures

`LintExtractor` carries source/output/rustc configuration. `Lint` stores name, doc lines, level, source path, and line. `Level` maps allow/warn/deny to output filenames. `RENAMES` defines redirect-only renamed lint entries.

## Control Flow

`extract_lint_docs` gathers lints from `.rs` files, generates example output, adds renamed lints, saves level pages, and generates group docs. Parsing scans `declare_lint!` blocks and doc comments. Example generation writes a temp Rust file, runs rustc with JSON errors, finds diagnostics for the lint, and replaces `{{produces}}`. Output is written to listing markdown pages with rename redirect JavaScript.

## Dependencies

Depends on `walkdir`, `tempfile`, `serde_json`, `rustc-literal-escaper`, filesystem/process APIs, and the `groups` module.

## Integration Points

Invoked by the CLI in `src/main.rs` and by Rust bootstrap tests. It integrates rustc source conventions, compiler execution, and rustc book markdown output.

## Risks

Parsing `declare_lint!` is text-based and sensitive to formatting. Example execution depends on a working rustc, target, linker, and unstable options. Validation mode turns warnings into errors and can block docs updates.

## Test/Build Signals

Signals include no lints found, lint style errors, example compile/output failures, generated listing files, and group generation failures.
