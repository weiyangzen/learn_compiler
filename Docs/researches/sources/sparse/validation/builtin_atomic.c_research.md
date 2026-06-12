# Research: sources/sparse/validation/builtin_atomic.c

## Purpose
This validation fixture exercises Sparse builtin handling behavior for `__builtin_atomic`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: fn, __sync_fetch_and_add, __sync_fetch_and_sub, __sync_fetch_and_or, __sync_fetch_and_and, __sync_fetch_and_xor, __sync_fetch_and_nand, __sync_add_and_fetch, __sync_sub_and_fetch, __sync_or_and_fetch, __sync_and_and_fetch, __sync_xor_and_fetch, __sync_nand_and_fetch, __sync_bool_compare_and_swap, __sync_val_compare_and_swap, __sync_synchronize, __sync_lock_test_and_set, __sync_lock_release. Includes: none.

## Control Flow
The validation runner invokes `default validation harness command using `$file``. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling builtin handling; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `__builtin_atomic` or execute `default validation harness command using `$file``. Expected comparison mode: expected diagnostic stderr block.
