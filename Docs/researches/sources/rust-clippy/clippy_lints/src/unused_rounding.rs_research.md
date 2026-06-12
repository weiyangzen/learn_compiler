# Research: sources/rust-clippy/clippy_lints/src/unused_rounding.rs

## Purpose
Implements the `UNUSED_ROUNDING` nursery lint, warning when whole-number floating literals are passed to `.ceil()`, `.floor()`, or `.round()`.

## Important APIs/Data Structures
`UnusedRounding` is an early lint pass. `is_useless_rounding` inspects AST method calls and returns the method symbol plus the receiver snippet for the replacement.

## Control Flow
`check_expr` calls `is_useless_rounding`; the helper matches method-call syntax, restricts to semantic float literals, strips underscores, parses as `f64`, and requires a zero fractional part before suggesting the literal alone.

## Dependencies
Uses AST-level `ExprKind::MethodCall`, token literal classification, `clippy_utils::source::snippet`, rustc `Symbol`, and diagnostic suggestion APIs.

## Integration Points
Runs as an early pass before typeck, so it is lightweight and syntax-oriented. It integrates with Clippy's lint registry via `declare_lint_pass!`.

## Risks
Because it is early and parse-based, it intentionally ignores constants, non-literal expressions, and parse failures. Very large or unusual float literals depend on `f64` parsing behavior.

## Test/Build Signals
UI tests should cover integer-valued float literals with suffixes/underscores, non-whole literals, other methods, and suggestion applicability. Build signals come from early-lint AST API compatibility.
