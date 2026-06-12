# Research: sources/rust/compiler/rustc_public/src/mir/pretty.rs

## Purpose
This module implements textual pretty printing for stable MIR bodies and several related display/debug hooks.

## Important APIs/data structures
It implements `Display` for `Ty` and `AssocKind`, `Debug` for `Place`, and exposes `function_body` for writing a complete MIR body. Internal helpers format statements, terminators, successor labels, assert messages, operands, constants, rvalues, aggregate literals, mutability, and raw pointer kinds.

## Control flow
`function_body` writes the function signature, local declarations, debug info, and each basic block. It delegates each statement to `pretty_statement` and each terminator to `pretty_terminator`. Terminator formatting first emits the head, then uses `successors`, `unwind`, and `pretty_successor_labels` to print targets. Rvalue and assertion formatting pattern-match on every supported enum variant.

## Dependencies
The module depends on MIR body types, type APIs, crate-definition naming, compiler-interface `with`, and standard `io::Write`. Type, const, and place pretty strings are delegated to compiler interface methods.

## Integration points
`Body::dump`, `CrateItem::emit_mir`, `Instance::emit_mir`, and internal pretty output use this module. It is also a debugging surface for tools inspecting stable MIR.

## Risks
Several branches are marked FIXME and fall back to debug output, so output is not complete or stable. `function_body` collects iterator results and uses an internal `unwrap` when closing blocks, which can panic after a writer error. Display output depends on compiler-interface TLS being set for types, constants, and places.

## Test/build signals
Tests should pretty-print representative MIR containing calls, switches, assertions, drops, aggregates, constants, debug info, and incomplete statement kinds. Writer error propagation should also be checked.
