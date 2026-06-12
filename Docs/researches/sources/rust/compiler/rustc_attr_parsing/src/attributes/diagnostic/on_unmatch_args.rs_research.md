# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/diagnostic/on_unmatch_args.rs

## Purpose
Parses `#[diagnostic::on_unmatch_args(...)]`, enabling custom diagnostics when macro arguments do not match.

## Important APIs/data structures
`OnUnmatchArgsParser` keeps a span and optional diagnostic `Directive`, and finalizes into `AttributeKind::OnUnmatchArgs`.

## Control flow
The accept closure feature-gates on `diagnostic_on_unmatch_args`, records the span, requires macro-definition placement, parses directive options using `Mode::DiagnosticOnUnmatchArgs`, and merges directives. Finalization returns `None` if no accepted attribute was seen.

## Dependencies
Uses shared diagnostic parsers, `MISPLACED_DIAGNOSTIC_ATTRIBUTES`, and `DiagnosticOnUnmatchArgsOnlyForMacros`.

## Integration points
The resulting directive is consumed by macro diagnostic paths that can refer to the macro name through `{This}`.

## Risks
Allowed target policy is broad at registration and the real macro-only check is local. Placeholder support is deliberately narrow, so tests should catch accidental generic support.

## Test/build signals
Test macro target acceptance, misplaced lints, feature gating, malformed options, `{This}` parsing, disallowed placeholder lints, and duplicate directive merge behavior.
