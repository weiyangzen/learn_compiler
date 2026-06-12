# Research: sources/rust/tests/ui/macros/typo-in-norepeat-expr-2.rs

## Purpose
This UI test documents macro expansion and diagnostics for `typo-in-norepeat-expr-2.rs` and locks in diagnostics such as : expected expression, found `$`; : there is an macro metavariable with this name in another macro matcher; : expected expression. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `err`, `err1`, `err2`, `metavariable`, `matcher`; functions: `main`. Important syntactic data under test: 6 match/pattern arm marker(s), 11 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: 15 annotated diagnostic expectation(s). Source length is 43 line(s). Representative expected diagnostics mention: : expected expression, found `$`; : there is an macro metavariable with this name in another macro matcher; : expected expression; : expected expression, found `$`.
