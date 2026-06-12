# Research: sources/rust-clippy/tests/ui/{literal_string_with_formatting_args}.rs

## Purpose
Regression check that `dbg!` generated file-name literals are not mistaken for literal strings containing formatting arguments.

## Important APIs/Data Structures
Primary lint: `clippy::literal_string_with_formatting_args`. Uses `dbg!`, crate attributes, and a local variable named after the lint.

## Control Flow
`another_bad` calls `dbg!("something")`; the file is check-pass even with the lint enabled.

## Dependencies
Depends on format-args lowering spans and Clippy UI check-pass mode.

## Integration Points
Protects macro span handling when Clippy uses `-Zflatten_format_args=no`.

## Risks
A false positive would flag standard `dbg!` expansions because generated literals can have root-context spans.

## Test/Build Signals
`//@check-pass` requires no diagnostics.
