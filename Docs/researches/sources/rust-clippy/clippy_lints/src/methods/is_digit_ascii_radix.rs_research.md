# Research: sources/rust-clippy/clippy_lints/src/methods/is_digit_ascii_radix.rs

## Purpose
`is_digit_ascii_radix.rs` detects `char::is_digit(10 or 16)` and suggests ASCII-specific predicates. The file is part of Clippy's `methods` lint area and reports through `IS_DIGIT_ASCII_RADIX`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_sugg`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for MSRV gates, constant evaluation, and type-checking results. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: gates suggestions on the configured minimum supported Rust version, evaluates literal or local constant arguments before linting, emits a direct replacement suggestion when spans and snippets are reliable, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint`. The file relies on diagnostic symbols such as no prominent `sym::` diagnostic names. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `is_digit_ascii_radix`. It reports through `IS_DIGIT_ASCII_RADIX`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module. MSRV integration prevents suggestions for APIs unavailable to the configured Rust version.

## Risks
Constant-evaluation based matches only cover values rustc can evaluate in this local context.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. MSRV tests should cover the threshold where the suggested API becomes available. Const-eval tests should include literal values, local constants, and nonconstant expressions. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_errors`, `rustc_hir`, `rustc_lint` and continued availability of the diagnostic symbols no prominent `sym::` diagnostic names.
