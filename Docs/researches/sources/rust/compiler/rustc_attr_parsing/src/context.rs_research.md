# Research: sources/rust/compiler/rustc_attr_parsing/src/context.rs

## Purpose
This file defines the central runtime context for built-in attribute parsing. It registers all parser implementations, gives each parser diagnostic and session access, provides common expectation helpers, and defines finalization and emission policy types.

## Important APIs/Data Structures
- `ATTRIBUTE_PARSERS` is a lazily initialized registry mapping attribute paths to parser acceptors, target policies, safety requirements, templates, and finalizers.
- `AcceptContext` is passed while parsing one syntactic attribute and carries spans, style, parsed description, safety, template, target, and session access.
- `SharedContext` and `FinalizeContext` hold shared session/lint/target data for parse and finalize phases.
- `ShouldEmit` controls whether errors/lints are emitted, delayed, or upgraded to fatal.
- `AttributeDiagnosticContext` builds structured parse diagnostics and suggestions.
- `ExpectNameValue` and `ExpectStringLiteral` abstract common parser-shape checks over multiple parser node types.

## Control Flow
The `attribute_parsers!` macro creates one thread-local state object per parser type, installs all accepted paths, and wires parse calls to `accept_fn` and end-of-list calls to `finalize`. During parsing, attribute-specific code uses `AcceptContext` helpers like `expect_list`, `expect_single`, `expect_name_value`, and `expect_string_literal`. On errors, helpers route through `AttributeDiagnosticContext`, which chooses parser-provided suggestions or template-derived suggestions.

## Dependencies
This file imports every individual built-in attribute parser module, the parser node wrappers from `parser.rs`, target policies from `target_checking.rs`, diagnostics from `session_diagnostics.rs`, and HIR/AST/session diagnostic types from rustc crates.

## Integration Points
`interface.rs` looks up `ATTRIBUTE_PARSERS` and constructs `AcceptContext`/`FinalizeContext`. Attribute parser modules implement the traits consumed by the macro. Lints are buffered through callbacks so diagnostics emitted before HIR lowering can be delayed until a node id is available.

## Risks
The registry panics if two parser types claim the same attribute path, making path ownership strict. Thread-local parser state means finalization order and `STATE_OBJECT.take()` are important; missed finalization could leak state between parsed attribute lists. `ShouldEmit::Nothing` still delays bugs, so callers must later reparse in an emitting mode as documented.

## Test/Build Signals
The most important build signal is successful compilation of the registry, because it imports and instantiates all listed parser types. UI tests should cover malformed attributes, duplicate keys, empty lists, parser suggestions, lint buffering, and limited early parsing modes.
