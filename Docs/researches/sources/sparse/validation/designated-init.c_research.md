# Research: sources/sparse/validation/designated-init.c

## Purpose
This validation fixture exercises Sparse attribute parsing/semantics behavior for `designated_init attribute`. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: s1, s2, nest1, nest2, ret_s1_positional, ret_s1_designated, ret_s2_positional, ret_s2_designated, ret_nest1_positional, ret_nest1_designated_outer, ret_nest1_designated_inner, ret_nest1_designated_both, ret_nest2_positional, ret_nest2_designated_outer, ret_nest2_designated_inner, ret_nest2_designated_both. Includes: none.

## Control Flow
The validation runner invokes `default validation harness command using `$file``. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling attribute parsing/semantics; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `designated_init attribute` or execute `default validation harness command using `$file``. Expected comparison mode: expected diagnostic stderr block.
