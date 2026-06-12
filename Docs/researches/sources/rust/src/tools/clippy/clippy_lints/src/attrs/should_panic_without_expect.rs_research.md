# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/should_panic_without_expect.rs

## Purpose
This helper implements `SHOULD_PANIC_WITHOUT_EXPECT`, requiring `#[should_panic]` tests to specify an expected panic message.

## Important APIs/Data Structures
`check(cx, attr)` inspects normal attribute arguments. It accepts both `#[should_panic = "..."]` and `#[should_panic(expected = "...")]` token forms.

## Control Flow
The function ignores non-normal attributes. It returns early for accepted equals syntax or delimited token syntax beginning with `expected = <literal>`. Otherwise it emits a placeholder suggestion for `#[should_panic(expected = /* panic message */)]`.

## Dependencies
It depends on parent constants, Clippy diagnostics, rustc AST token and attribute argument types, early lint context, symbols, and applicability.

## Integration Points
`PostExpansionEarlyAttributes::check_attribute` calls this for attributes named `should_panic`.

## Risks
Token matching is narrow and may miss semantically equivalent but syntactically different forms. The emitted suggestion has placeholders and is not machine-applicable.

## Test/Build Signals
Tests should cover bare `should_panic`, equals syntax, expected-name syntax, malformed arguments, and non-normal/doc-comment attributes.
