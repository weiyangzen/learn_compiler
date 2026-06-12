# Research: sources/rust/tests/ui/macros/tokenstream-ice-issue-149954.rs

## Purpose
This UI test documents macro expansion and diagnostics for `tokenstream-ice-issue-149954.rs`. The file-level comments identify the scenario as: Regression test for ICE https://github.com/rust-lang/rust/issues/149954. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include structs: `A`; enums: `A`.

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. There is no substantial runtime entry point; the compile-time behavior is the test surface.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `edition: 2024`. Edition-specific parsing is part of the integration contract.

## Risks
Diagnostic text, labels, and span placement are brittle because the test contains explicit `ERROR`/`WARN`/`HELP` expectations. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: edition-specific parsing, 11 annotated diagnostic expectation(s). Source length is 23 line(s). Representative expected diagnostics mention: expected one of `(`, `,`, `=`, `{`, or `}`, found keyword `const`; malformed `cfg` attribute input; malformed `cfg` attribute input; expected trait, found struct `A`.
