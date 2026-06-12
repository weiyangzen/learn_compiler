# Research: sources/rust/tests/ui/macros/trace-macro.rs

## Purpose
This UI test documents macro expansion and diagnostics for `trace-macro.rs`, with emphasis on trace_macros! expansion logging and error recovery. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include functions: `main`. Important syntactic data under test: 3 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `compile-flags: -Z trace-macros`; `build-pass (FIXME(62277): could be check-pass?)`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: build-pass success, check-pass success, custom compile flags, 3 annotated diagnostic expectation(s). Source length is 10 line(s). Representative expected diagnostics mention: trace_macro; expanding `println!; to `{.
