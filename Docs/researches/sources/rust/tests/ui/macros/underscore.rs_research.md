# Research: sources/rust/tests/ui/macros/underscore.rs

## Purpose
This UI test documents macro expansion and diagnostics for `underscore.rs` and preserves the compiler behavior exercised by the contained Rust program. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `underscore`. Important syntactic data under test: 1 match/pattern arm marker(s), 1 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. There is no substantial runtime entry point; the compile-time behavior is the test surface.

## Dependencies
The test is largely self-contained and depends primarily on the standard prelude plus compiler builtins. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `ignore-auxiliary (used by `./main.rs`)`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: default UI compiletest expectations. Source length is 8 line(s).
