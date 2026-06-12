# Research: sources/rust/tests/ui/macros/macro_rules-unmatchable-literals.rs

## Purpose
This UI test covers `macro_rules-unmatchable-literals` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Pinning tests for things that don't work to make sure we notice if that changes; This can't happen for Hex and Decimal as things like `123A` and `0xFFG`.

## Important APIs/Data Structures
- Local macros: `binary_with_bad_digit`, `octal_with_bad_digit`.
- Attributes/directives include `crate_type = "lib"`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
