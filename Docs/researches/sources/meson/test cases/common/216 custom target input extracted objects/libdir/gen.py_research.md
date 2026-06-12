# Research: sources/meson/test cases/common/216 custom target input extracted objects/libdir/gen.py

## Purpose
This Python/script helper supports the `216 custom target input extracted objects` Meson regression case for custom target input extracted objects. It is used as a generator, checker, wrapper, fake tool, or custom-command helper for the adjacent build definitions.

## Important APIs/Data Structures
Important script APIs/data structures are imports `sys`, functions none visible, classes none visible, and command-line entry handling `implicit/top-level`.

## Control Flow
Meson or the test harness invokes this script from a custom target, generator, run target, test, or fake external-project step. Control flows through top-level argument parsing or helper functions, performs file generation/copying/comparison/tool emulation, and exits with status to signal success or failure.

## Dependencies
Dependencies are Python, command-line arguments supplied by Meson substitutions such as `@INPUT@`/`@OUTPUT@`, and any local files it reads or writes. Neighbor files in scope include `check_object.py`, `libdir/meson.build`, `libdir/source.c`, `meson.build`.

## Integration Points
The script is an integration point for Meson custom target semantics, generator semantics, quoting behavior, dependency tracking, external project wrapping, or test validation.

## Risks
Argument ordering, path handling, newline handling, executable bits, and exit codes are part of the test contract. Rewriting the helper too generally can hide the edge case that the test is meant to expose.

## Test/Build Signals
Signals are the expected generated output files, no unexpected stderr/stdout unless the case checks it, and a zero or deliberately nonzero exit code matching the Meson test expectation.
