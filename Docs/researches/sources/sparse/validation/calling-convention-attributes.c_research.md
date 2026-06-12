# Research: sources/sparse/validation/calling-convention-attributes.c

## Purpose
This validation fixture exercises Sparse attribute parsing/semantics behavior for `Calling convention attributes`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: c1, void, c_1, s1, s_1, f1, f_1, c2ptr, c_2ptr, s2ptr, s_2ptr, f2ptr, f_2ptr. Includes: none.

## Control Flow
The validation runner invokes `default validation harness command using `$file``. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling attribute parsing/semantics; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `Calling convention attributes` or execute `default validation harness command using `$file``. Expected comparison mode: exit status and diagnostics are the primary oracle.
