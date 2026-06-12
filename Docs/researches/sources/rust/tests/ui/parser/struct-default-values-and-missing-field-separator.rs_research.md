# Research: sources/rust/tests/ui/parser/struct-default-values-and-missing-field-separator.rs

## Purpose
This UI parser test covers struct field default value syntax and missing field separators. It ensures experimental field defaults are diagnosed and that missing commas or colons in struct definitions produce focused parser errors.

## Important APIs/Data Structures
The file declares enum `E`, structs `S`, `S1`, and `S2`, a `const fn foo`, and `main`. The relevant syntax forms are named struct fields with type annotations, attempted defaults after `=`, and malformed separators such as omitted commas or `field1 = i32`.

## Control Flow
The parser first accepts `S` fields syntactically enough to report experimental default values. It then parses `S1`, where missing commas cause `expected ',', or '}', found ...` errors before continuing to diagnose later default values. `S2` tests recovery when `:` is replaced by `=` or `;`.

## Dependencies
The test uses only builtin Rust syntax and the local `E` and `foo` symbols to make default expressions look realistic. It depends on parser diagnostics and feature-gate reporting for struct field defaults.

## Integration Points
Inline `//~ ERROR` annotations drive the UI test harness. The file is an integration point between struct item parsing, expression parsing inside default values, and parser recovery after missing separators.

## Risks
Changes to experimental field default parsing could alter whether errors are emitted by the parser or a later feature gate. Recovery changes may suppress downstream diagnostics or cascade extra errors in `S1` and `S2`.

## Test/Build Signals
The expected build result is compile failure with the annotated default-value and separator diagnostics. Successful UI output confirms the parser both recognizes the experimental syntax and recovers from malformed field lists.
