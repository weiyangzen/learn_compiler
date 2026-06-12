# Research: sources/rust/tests/ui/proc-macro/span-absolute-posititions.rs
## Purpose
This file is a proc-macro UI regression test for `span absolute posititions`. It records compiler behavior for this focused source fixture. The leading source comment notes: `ignore-tidy-tab`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate assert_span_pos;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: assert-span-pos.rs`
- Inline diagnostic expectation: `assert_span_pos::assert_span_pos!(0, 35); //~ ERROR line/column mismatch: (0, 35) != (21, 35)`
- Inline diagnostic expectation: `assert_span_pos::assert_span_pos!(22, 0); //~ ERROR line/column mismatch: (22, 0) != (22, 35)`
- Source size: 24 lines; non-comment Rust tokens are present in this listed file only.
