# Research: sources/rust/tests/ui/macros/unreachable-format-arg.rs

## Purpose
This UI test documents macro expansion and diagnostics for `unreachable-format-arg.rs`, with emphasis on format-argument parsing and diagnostic spans. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`. Important syntactic data under test: 1 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `run-fail`; `needs-subprocess`; `revisions: edition_2015 edition_2021`; `[edition_2015]edition:2015`; `[edition_2021]edition:2021`; `[edition_2015]error-pattern:internal error: entered unreachable code: x is {x}`; `[edition_2021]error-pattern:internal error: entered unreachable code: x is 5`. Edition-specific parsing is part of the integration contract.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: edition-specific parsing. Source length is 16 line(s).
