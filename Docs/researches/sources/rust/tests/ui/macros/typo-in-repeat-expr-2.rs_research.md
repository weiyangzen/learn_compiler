# Research: sources/rust/tests/ui/macros/typo-in-repeat-expr-2.rs

## Purpose
This UI test documents macro expansion and diagnostics for `typo-in-repeat-expr-2.rs` and locks in diagnostics such as attempted to repeat an expression containing no syntax variables matched as repeating at this depth; expected a repeatable metavariable: `$arg`; this similarly named macro.... It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `mn`, `mnr`, `err`, `metavariable`; functions: `main`. Important syntactic data under test: 3 match/pattern arm marker(s), 6 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: 7 annotated diagnostic expectation(s). Source length is 28 line(s). Representative expected diagnostics mention: attempted to repeat an expression containing no syntax variables matched as repeating at this depth; expected a repeatable metavariable: `$arg`; this similarly named macro metavariable is unrepeatable; attempted to....
