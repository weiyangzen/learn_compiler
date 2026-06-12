# Research: sources/rust-clippy/tests/ui/writeln_empty_string_unfixable.rs

## Purpose
Covers cases where the empty-string warning is valid but rustfix should not suggest an edit because comments or multiline macro spans make rewriting unsafe.

## Important APIs/Data Structures
Primary lint: `clippy::writeln_empty_string`. Uses `writeln!`, `std::io::Write`, comments inside macro arguments, and escaped multiline empty strings.

## Control Flow
`issue_16251` contains several diagnostic cases with comments positioned inside the macro call.

## Dependencies
Depends on macro span analysis and rustfix applicability.

## Integration Points
Protects source-preserving suggestion behavior for formatting macro lints.

## Risks
A mechanical fix could discard comments or rewrite a multiline literal incorrectly.

## Test/Build Signals
Expected diagnostics appear without fix suggestions.
