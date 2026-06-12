# Research: sources/rust/src/tools/tidy/src/style.rs

## Purpose

`style.rs` implements broad textual style checks for the Rust repository. It enforces line/file length policy, whitespace rules, forbidden directives, `dbg!` usage, TODO/XXX policy, unsafe documentation heuristics, doctest ignore explanations, CSS indentation, compiler-comment punctuation, and problematic magic constants.

## Important APIs and Data Structures

The public API is `check(path, tidy_ctx)`. Important helpers include `generate_problems`, `generate_problematic_strings`, `contains_problematic_const`, `line_is_url`, `should_ignore`, `long_line_is_ok`, `contains_ignore_directives`, `is_in`, `skip_markdown_path`, and `is_unexplained_ignore`. `Directive` tracks deny versus used/unused ignore directives. Constants define column limits, file length, configurable check names, and diagnostic message text.

## Control Flow

`check` builds a skip predicate for supported file types, creates a regex set for problematic constants, and walks the provided tree. For each file, it computes whether rustfmt covers line length, parses ignore directives, then scans lines for style violations. It tracks leading/trailing newlines, non-comment line counts, safety comments, and comment-block backtick balance. After scanning, it reports file-level newline/length issues and unnecessary ignore directives.

## Dependencies

The module depends on `regex::RegexSetBuilder`, `rustc_hash::FxHashMap`, `std::sync::LazyLock`, `crate::walk`, and diagnostics. It relies on textual heuristics and path conventions for tests, compiler files, rustdoc CSS, and documentation directories.

## Integration Points

`main.rs` runs `style::check` separately over `src`, `tests`, `compiler`, and `library`. Other tidy code also uses some style helpers in tests. Ignore directives in source files are part of the integration contract.

## Risks

The checker is intentionally heuristic and can produce false positives around comments, doc attributes, code blocks, generated files, and long URLs. Adding a configurable check requires updating both `CONFIGURABLE_CHECKS` and destructuring in `check`. Some checks are suppressed for rustfmt-managed Rust files, so coverage differs by path.

## Test and Build Signals

`x test tidy` is the main integration signal. `style/tests.rs` covers problematic-constant detection. Failures include file paths, line numbers for line-level issues, and file-level messages for newline or length problems.
