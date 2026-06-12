# Research: sources/sparse/validation/Waddress-space-from.c

## Purpose
This validation fixture exercises Sparse warning-option behavior for `Waddress-space-from`. The directive description says: Test the removal of AS from a pointer but only. The source is intentionally small and is meant to be consumed by the validation harness rather than by production code.

## Important APIs/Data Structures
The fixture's observable API is its `check-*` comment contract, especially `check-name` and `check-command`. Source-level constructs referenced in the file include: s, address_space, expl, OK, ulong, obj_t. Includes: none.

## Control Flow
The validation runner invokes `sparse -Wno-cast-from-as $file`. Sparse parses the declarations/expressions in this file, applies the relevant warning, type, preprocessing, expansion, or backend path, and then compares emitted diagnostics or output against the embedded `check-*` expectations.

## Dependencies
Depends on the Sparse validation harness, the command named in `check-command`, and the front-end/backend subsystem implied by the fixture area. Header dependencies are limited to: none.

## Integration Points
The file integrates with validation discovery through embedded comments. It is a regression input for the subsystem handling warning-option; changes in parser, evaluator, target, warning, IR, or backend behavior can alter its expected output.

## Risks
The fixture may be sensitive to diagnostic wording, target defaults, warning defaults, or command-line options. Known-to-fail marker: no. Because the file is small, accidental edits can remove the specific construct being tested.

## Test/Build Signals
Primary signal: run the validation harness entry for `Waddress-space-from` or execute `sparse -Wno-cast-from-as $file`. Expected comparison mode: expected diagnostic stderr block.
