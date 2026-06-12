# Research: sources/sparse/validation/context.c

## Purpose
This validation fixture exercises Sparse attribute parsing/semantics behavior for `Check -Wcontext`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: __cond_lock, __context__, a, context, r, _ca, ca, good_paired1, good_paired2, good_paired3, good_lock1, good_lock2, good_lock3, good_unlock1, good_unlock2, warn_lock1, warn_lock2, warn_lock3. Includes: none.

## Control Flow
The validation runner invokes `default validation harness command using `$file``. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling attribute parsing/semantics; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `Check -Wcontext` or execute `default validation harness command using `$file``. Expected comparison mode: expected diagnostic stderr block.
