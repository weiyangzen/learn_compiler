# Research: sources/rust/tests/ui/macros/trace_faulty_macros.rs

## Purpose
This UI test documents macro expansion and diagnostics for `trace_faulty_macros.rs`. The file-level comments identify the scenario as: this should be expr vvv. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `my_faulty_macro`, `pat_macro`, `my_recursive_macro`, `my_macro`, `test`; functions: `main`, `use_bang_macro_as_attr`, `use_derive_macro_as_attr`, `foo`. Important syntactic data under test: 7 match/pattern arm marker(s), 16 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main, use_bang_macro_as_attr, use_derive_macro_as_attr, foo`.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `compile-flags: -Z trace-macros`.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: custom compile flags, 5 annotated diagnostic expectation(s). Source length is 55 line(s). Representative expected diagnostics mention: no rules; expected expression; recursion limit; `derive` may only be applied to `struct`s.
