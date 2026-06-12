# Research: sources/rust/library/proc_macro/src/diagnostic.rs

## Purpose
Defines the unstable public proc_macro diagnostic builder API and conversion to bridge diagnostics for emission by the compiler.

## Important APIs/Data Structures
Defines enum `Level`, trait `MultiSpan` with impls for `Span`, `Vec<Span>`, and `&[Span]`, struct `Diagnostic`, macro-generated child methods for error/warning/note/help, iterator `Children<'a>`, and methods for construction, mutation, inspection, child iteration, and `emit`.

## Control Flow
Users build diagnostics with `new` or `spanned`, optionally chain child diagnostics, inspect or mutate fields, then call `emit`. `emit` recursively converts public `Diagnostic` values into `crate::bridge::Diagnostic<bridge::client::Span>` and sends them through `client::Methods::emit_diagnostic`.

## Dependencies
Depends on public `Span`, bridge diagnostic structures, and the client bridge method for diagnostic emission. The API is gated by `proc_macro_diagnostic` instability attributes.

## Integration Points
Connects proc macro authors' diagnostic construction API to the compiler-side diagnostic reporting implementation over the bridge.

## Risks
The API is unstable and non-exhaustive at the level enum. Recursive child conversion must preserve spans, levels, and messages. Emitting consumes the diagnostic, so builder ergonomics and ownership are part of the public contract.

## Test/Build Signals
Compiler/proc_macro UI tests for diagnostic emission, child messages, and spans are the relevant signals. Bridge failures appear as missing or malformed diagnostics.
