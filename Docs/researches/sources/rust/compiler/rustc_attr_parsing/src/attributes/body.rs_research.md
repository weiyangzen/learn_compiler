# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/body.rs

## Purpose
This file contains parsers for attributes that can appear inside function bodies. In the listed source, it only handles `coroutine`.

## Important APIs and Data Structures
`CoroutineParser` implements `NoArgsAttributeParser` for `sym::coroutine`. It creates `AttributeKind::Coroutine` and allows the attribute only on closures.

## Control Flow
The no-args parser framework validates that no arguments are present, validates the target against a closure allow-list, then calls the `CREATE` function to produce the attribute kind.

## Dependencies
The file imports the attribute parser prelude, which supplies `NoArgsAttributeParser`, `Symbol`, `sym`, `AllowedTargets`, `Allow`, `Target`, `Span`, and `AttributeKind`.

## Integration Points
This parser integrates with the shared attribute acceptance pipeline for body-level targets. The structured output is available to later coroutine/generator lowering or validation.

## Risks
Because only closures are allowed, target classification must be correct before this parser runs. Any future body-level attributes added here should preserve the distinction between expression/body targets and item targets.

## Test/Build Signals
Tests should cover `#[coroutine]` on closures, rejection or target diagnostics on non-closure items, and argument rejection for list/name-value forms.
