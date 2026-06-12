# Research: sources/rustfmt/src/parse/macros/asm.rs

## Purpose
This file provides a narrow helper to parse `asm!`-style macro arguments using rustc's assembly macro parser.

## Important APIs/Data Structures
`parse_asm` takes a `RewriteContext` and `ast::MacCall`, clones the macro token stream, builds a parser through the parent macro parsing module, and returns `Option<Vec<AsmArg>>`.

## Control Flow
The helper constructs a parser from the macro tokens and calls `parse_asm_args` with the macro span and `ast::AsmMacro::Asm`. Parser success becomes `Some(args)`; parser failure becomes `None`.

## Dependencies
It depends on rustc AST, rustc parse assembly APIs, and `RewriteContext`. The parser construction is delegated to `parse/macros/mod.rs`.

## Integration Points
This is intended for macro rewriting code that wants structured access to inline assembly arguments rather than treating the body as opaque tokens.

## Risks
The function is marked `#[allow(dead_code)]`, so it may be unused or only conditionally reachable. It always parses as `Asm`, not other assembly macro variants. It suppresses detailed parse errors by returning `None`.

## Test/Build Signals
No unit tests are present. Useful signals would be rustfmt fixtures for valid and invalid `asm!` invocations and build compatibility with rustc parser API changes.
