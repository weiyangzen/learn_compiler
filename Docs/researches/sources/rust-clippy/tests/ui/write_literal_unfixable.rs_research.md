# Research: sources/rust-clippy/tests/ui/write_literal_unfixable.rs

## Purpose
Tests write-literal diagnostics where rustfix should not attempt a suggestion due to hard raw-string escaping cases.

## Important APIs/Data Structures
Primary lint: `clippy::write_literal`. Uses `writeln!`, raw string formats, character literals, and `std::io::Write`.

## Control Flow
Both calls in `escaping` trigger the lint, with `//@no-rustfix` disabling automatic edits.

## Dependencies
Depends on format-args parsing and rustfix applicability metadata.

## Integration Points
Complements the fixable write literal test by covering quote/hash delimiter edge cases.

## Risks
Automatic fixes here can produce invalid raw strings or changed output.

## Test/Build Signals
UI expects diagnostics but no rustfix application.
