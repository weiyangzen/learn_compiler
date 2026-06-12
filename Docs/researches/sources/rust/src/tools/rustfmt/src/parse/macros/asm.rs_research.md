# Research: sources/rust/src/tools/rustfmt/src/parse/macros/asm.rs

## Purpose
This file provides a small adapter for parsing `asm!` macro arguments with rustc's inline assembly parser.

## Important APIs/data structures
`parse_asm` accepts a `RewriteContext` and `ast::MacCall` and returns `Option<Vec<AsmArg>>`.

## Control flow
The function clones the macro token stream, builds a rustc parser through the local macro parser helper, and calls `parse_asm_args` with `ast::AsmMacro::Asm`. Parser errors are converted to `None`.

## Dependencies
It depends on `rustc_parse::parser::asm::{parse_asm_args, AsmArg}`, `RewriteContext`, and `parse::macros::build_parser`.

## Integration points
Macro formatting can call this when it needs a structured view of inline assembly operands instead of treating the macro token stream as opaque text.

## Risks
The function is marked `dead_code`, so it may lag behind rustc parser changes unless tests exercise call sites elsewhere. It only handles `Asm`, not other assembly macro variants.

## Test/build signals
Relevant signals are build compatibility with rustc parser APIs and formatting tests for inline assembly macros if this path is enabled.
