# Research: sources/sparse/validation/expand/builtin_isinf.c

## Purpose
This validation fixture exercises Sparse IR expansion and constant lowering behavior for `builtin_isinf expand`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: test, __builtin_isinf, __builtin_inff, __builtin_inf, __builtin_infl. Includes: none.

## Control Flow
The validation runner invokes `test-linearize -Wno-decl $file`. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling IR expansion and constant lowering; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: yes. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `builtin_isinf expand` or execute `test-linearize -Wno-decl $file`. Expected comparison mode: stdout ignored.
