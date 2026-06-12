# Research: sources/rust/compiler/rustc_public/src/mir/visit.rs

## Purpose
This module defines stable MIR visitor traits for immutable and mutable traversal, plus helper location and place-context types.

## Important APIs/data structures
The `make_mir_visitor!` macro generates `MirVisitor` and `MutMirVisitor`. Visitors expose paired `visit_*` and `super_*` methods for bodies, blocks, locals, statements, terminators, spans, places, rvalues, operands, constants, types, regions, args, assert messages, projection elements, and debug info. `Location`, `PlaceRef`, and `PlaceContext` provide span/context metadata.

## Control flow
Default `visit_*` methods call their matching `super_*` methods. Super methods destructure MIR nodes and recursively visit subcomponents. `super_body!` visits blocks, return local, argument locals, inner locals, debug info, and body span. Place traversal differs for immutable and mutable visitors: immutable traversal supplies a `PlaceRef` prefix for each projection, while mutable traversal visits projection elements directly.

## Dependencies
The module depends on all MIR body definitions, public type/const/region APIs, `Error`, `Opaque`, and `Span`.

## Integration points
Analysis and transformation tools implement these traits to inspect or mutate stable MIR. The visitor design mirrors rustc internal MIR visitors and is the extension point for custom passes over public MIR.

## Risks
The file explicitly requires exhaustive matches and fields to prevent missing new MIR variants. If a new opaque-backed type becomes structured, calls to `visit_opaque` should fail compilation and force a visitor update. Mutable traversal can alter local indices, projections, and types, so implementors must preserve body invariants.

## Test/build signals
Compilation catches non-exhaustive updates. Tests should implement visitors that count or mutate every node kind, verify locations for statements/terminators, check `PlaceContext::is_mutating`, and ensure traversal order includes locals, debug info, and spans.
