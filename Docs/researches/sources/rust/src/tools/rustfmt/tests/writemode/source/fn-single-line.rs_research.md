# Research: sources/rust/src/tools/rustfmt/tests/writemode/source/fn-single-line.rs

## Purpose

This writemode fixture tests single-line function formatting while rustfmt emits checkstyle output. It contains intentionally irregular spacing and many function body shapes to exercise diagnostics produced by a non-overwriting emit mode.

## Important APIs and Data Structures

Key directives are `rustfmt-fn_single_line: true` and `rustfmt-emit_mode: checkstyle`. Important syntax cases include expression bodies, statement bodies, local declarations, empty functions, return types, where clauses, nested blocks, match expressions, comments, long identifiers, macros, and trait default methods.

## Control Flow

The writemode harness formats the source in checkstyle mode and validates the reported changes rather than simply overwriting the source. The functions themselves are not meant to run.

## Dependencies

Dependencies are rustfmt's single-line function option, checkstyle emitter, parser, and diff/reporting path for writemode tests. Names such as `T` and `Bar` are unresolved because semantic compilation is not required.

## Integration Points

It integrates with rustfmt writemode regression tests and overlaps with JSON emit-mode coverage through a similar fixture. It helps ensure formatting changes are represented correctly in checkstyle diagnostics.

## Risks

Risks include normalizing malformed spacing or removing cases with comments and trait methods, which would reduce coverage of single-line eligibility and non-eligibility. Changing the emit directive would make it test a different reporting backend.

## Test and Build Signals

Signals are rustfmt writemode tests for checkstyle output. Compiler output is not a useful signal because the fixture is syntactic and intentionally incomplete.
