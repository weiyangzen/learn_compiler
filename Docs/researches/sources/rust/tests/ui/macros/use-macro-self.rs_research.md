# Research: sources/rust/tests/ui/macros/use-macro-self.rs

## Purpose
This UI test documents macro expansion and diagnostics for `use-macro-self.rs` and preserves the compiler behavior exercised by the contained Rust program. It belongs to the `macros` slice of UI coverage and should be read as a regression test for the exact compiler phase behavior implied by the source and annotations.

## Important APIs/Data Structures
Declared symbols include macros: `returns`; functions: `main`. Important syntactic data under test: 1 macro invocation(s).

## Control Flow
The test enters through macro definition or invocation sites, then relies on expansion before parsing, name resolution, type checking, or diagnostic emission observes the generated tokens. Entry points/functions present: `main`.

## Dependencies
Explicit imports/extern crates: `use_macro_self`, `use_macro_self::foobarius::{self}`. Compiletest auxiliary directives connect it to helper crates: `aux-build:use-macro-self.rs`. Compiler subsystems involved: macro_rules!, builtin macros, token streams, attribute expansion, and syntax-extension recovery.

## Integration Points
Integrated through the Rust compiletest UI suite under `sources/rust/tests/ui/macros`, where annotations and companion stderr/stdout files define the expected behavior. Harness directives in this file include `check-pass`; `aux-build:use-macro-self.rs`.

## Risks
Behavioral drift is most likely to appear as changed acceptance, changed runtime output, or changed compiletest normalization. Macro parser, token pretty-printing, and expansion-order changes can alter both accepted syntax and emitted messages.

## Test/Build Signals
Signals: check-pass success. Source length is 13 line(s).
