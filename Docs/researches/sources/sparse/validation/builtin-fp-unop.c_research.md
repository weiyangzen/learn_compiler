# Research: sources/sparse/validation/builtin-fp-unop.c

## Purpose
This validation fixture exercises Sparse builtin handling behavior for `builtin float-point unop`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: test_not_enough_args, __builtin_isfinite, __builtin_isinf, __builtin_isinf_sign, __builtin_isnan, __builtin_isnormal, __builtin_signbit, test_too_many_args, test_non_float, test_float, test_double, test_ldouble, test_constant. Includes: none.

## Control Flow
The validation runner invokes `sparse -Wno-decl $file`. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling builtin handling; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `builtin float-point unop` or execute `sparse -Wno-decl $file`. Expected comparison mode: expected diagnostic stderr block.
