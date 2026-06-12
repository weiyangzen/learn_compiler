# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/dummy.rs

## Purpose
Defines `#[rustc_dummy]`, a minimal parser used as a placeholder or parser-table sentinel.

## Important APIs/data structures
`RustcDummyParser` implements `SingleAttributeParser`, accepts `sym::rustc_dummy`, ignores duplicates, and always returns `AttributeKind::Dummy`.

## Control flow
`convert` ignores `AcceptContext` and `ArgParser`; the template is `Word`, so diagnostics advertise no arguments even though conversion itself does not inspect them.

## Dependencies
Uses `AttributeTemplate`, `AttributeKind`, `Symbol`, `OnDuplicate`, `SingleAttributeParser`, and all-target allowance.

## Integration points
Registered like other single parsers and produces a semantic marker for any downstream code that recognizes `AttributeKind::Dummy`.

## Risks
Because `convert` does not call argument validators, malformed arguments may be handled only by outer template/attribute infrastructure.

## Test/build signals
Basic parser-table tests should confirm accepted word form, duplicate ignore policy, and resulting `Dummy` attribute.
