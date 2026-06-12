# Research: sources/rust-clippy/tests/ui/writeln_empty_string.rs

## Purpose
Tests replacing `writeln!(dst, "")` with `writeln!(dst)` when the format string is empty.

## Important APIs/Data Structures
Primary lint: `clippy::writeln_empty_string`. Uses `writeln!`, `write!`, `Vec<u8>`, and `std::io::Write`.

## Control Flow
Two empty-string `writeln!` calls trigger; `writeln!(v)`, a space string, and `write!(v, "")` are controls.

## Dependencies
Depends on formatting macro parsing and Clippy UI expected diagnostics.

## Integration Points
Validates a simple macro rewrite with different destination expressions.

## Risks
The lint should not flag nonempty whitespace or `write!` calls.

## Test/Build Signals
UI comments expect `writeln_empty_string` warnings.
