# Research: sources/rust-clippy/clippy_lints/src/methods/open_options.rs

## Purpose
This file implements checks for `NONSENSICAL_OPEN_OPTIONS` and `SUSPICIOUS_OPEN_OPTIONS`. It analyzes `std::fs::OpenOptions`, Tokio open options, and related file options builders to detect duplicate settings, contradictory combinations, and create-without-defined-truncate behavior.

## Important APIs/Data Structures
The main API is `pub(super) fn check(cx, e, recv)`. `is_open_options` recognizes standard and Tokio open-options types. `Argument` records whether an option argument is a literal boolean `Set(bool)` or `Unknown`. `OpenOption` enumerates tracked builder methods: `Append`, `Create`, `CreateNew`, `Read`, `Truncate`, and `Write`, and implements `Display` for diagnostics. `get_open_options` recursively walks the builder chain and collects `(OpenOption, Argument, Span)`. `check_open_options` evaluates the collected settings with an `FxHashMap`.

## Control Flow
`check` runs when `.open(...)` is called. It resolves the method implementation and verifies the impl self type is an open-options type. It then recursively walks the receiver chain. For each recognized option setter with an argument, it records the option, literal value if available, and method span. The recursion stops successfully at recognized constructors such as `OpenOptions::new`, `File::options`, or Tokio equivalents. `check_open_options` first emits duplicate-option diagnostics, then reports `read(true)` plus `truncate(true)` without `write(true)`, `append(true)` plus `truncate(true)`, and `create(true)` without explicit `truncate(...)` or `append(true)`.

## Dependencies
Dependencies include `clippy_utils::diagnostics::{span_lint, span_lint_and_then}`, `clippy_utils::{paths, sym}`, `clippy_utils::res::MaybeDef`, rustc AST boolean literal kinds, rustc HIR expressions, rustc type APIs, `FxHashMap`, spans, and `super::{NONSENSICAL_OPEN_OPTIONS, SUSPICIOUS_OPEN_OPTIONS}`.

## Integration Points
`mod.rs` calls this checker from the `(sym::open, [_])` arm. The file integrates with Clippy path utilities for Tokio-specific types and constructors, and with rustc method resolution to ensure `.open` belongs to an options builder. Trait-provided methods in the chain cause `get_open_options` to return false, preventing extension-trait false positives.

## Risks
Unknown boolean arguments are preserved as `Unknown`, so some problematic runtime combinations cannot be conclusively linted. The recursive chain walker rejects unexpected expression forms, which avoids false positives but can miss builder values stored in locals or passed through helper functions. The `create(true)` suspicious warning is maybe-correct because callers may intentionally preserve existing file contents; the diagnostic offers multiple help messages. Duplicate detection keys by option kind, so repeated calls with the same or different values both lint.

## Test/Build Signals
Tests should cover duplicate setters, `read(true).truncate(true)`, `append(true).truncate(true)`, `create(true)` without truncate or append, explicit `truncate(false)`, unknown boolean variables, stored builders that should not be analyzed, extension traits, standard `OpenOptions`, `File::options`, and Tokio options. Build risks include diagnostic item/path changes for standard or Tokio open-options types and rustc method-resolution API changes.
