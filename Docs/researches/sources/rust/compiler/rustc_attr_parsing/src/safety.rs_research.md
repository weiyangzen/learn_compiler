# Research: sources/rust/compiler/rustc_attr_parsing/src/safety.rs

## Purpose
This file enforces whether an attribute must or must not be wrapped in `unsafe(...)`. It implements safety checking for built-in attributes based on parser-declared `AttributeSafety`.

## Important APIs/Data Structures
- `AttributeParser::check_attribute_safety` validates actual AST `Safety` against expected `AttributeSafety`.
- `AttributeSafety::Unsafe { unsafe_since }` represents attributes that require unsafe wrapping, possibly edition-gated.
- `UNSAFE_ATTR_OUTSIDE_UNSAFE` is emitted for pre-hard-error edition cases.
- `InvalidAttrUnsafe` and `UnsafeAttrOutsideUnsafe` diagnostics report extraneous or missing unsafe.

## Control Flow
The method exits early under `ShouldEmit::Nothing`. Unsafe attributes wrapped in `unsafe(...)` pass. Unsafe attributes without wrapping either emit an error or a lint depending on the `unsafe_since` edition and the attribute path span's edition. Normal attributes wrapped in `unsafe(...)` emit an invalid-unsafe error. `Safety::Safe` is treated as an unexpected delayed bug.

## Dependencies
The file depends on AST safety markers, HIR attribute paths, lint IDs, spans, session diagnostics, and the parser emission mode.

## Integration Points
`interface.rs` calls `check_attribute_safety` for known parsed attributes, unknown lowered attributes, and single-attribute parsing. Target-specific attribute parsers declare safety requirements through the registry in `context.rs`.

## Risks
Span selection matters for edition checks and macro-generated suggestions. The code suppresses machine suggestions for some expansion cases after inspecting snippets, so source-map behavior can influence diagnostics. Any new safety variant in AST would need explicit handling.

## Test/Build Signals
UI tests should cover unsafe built-in attributes with and without wrapping across editions, normal attributes incorrectly wrapped in `unsafe`, macro-generated attributes, and lint-to-error transition behavior.
