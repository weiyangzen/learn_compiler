# Research: sources/rust/tests/ui/macros/unknown-builtin.rs

## Purpose
This UI test documents macro expansion and diagnostics for `unknown-builtin.rs`. The file-level comments identify the scenario as: Defining another `line` builtin macro should not cause an error.. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `unknown`, `line`, `with`, `should`; functions: `main`. Important syntactic data under test: 2 match/pattern arm marker(s), 4 macro invocation(s). Feature gates in play: `rustc_attrs`.

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: 1 annotated diagnostic expectation(s). Source length is 14 line(s). Representative expected diagnostics mention: cannot find a built-in macro with name `unknown`.
