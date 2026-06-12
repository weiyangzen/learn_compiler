# Research: sources/rust/compiler/rustc_public/src/unstable/convert/stable/mir.rs

## Purpose

`stable/mir.rs` converts rustc MIR bodies, statements, rvalues, operands, places, terminators, constants, allocations, and mono items into stable MIR structures.

## Important APIs and Data Structures

- `Stable` impls cover `mir::Body`, debug info, `StatementKind`, `Rvalue`, borrow/cast/read kinds, operands, `Place`, `PlaceElem`, user type projections, locals, unwind actions, intrinsics, assert messages, binary/unary ops, aggregate kinds, inline asm, terminators, allocations, global allocations, MIR constants, `ErrorHandled`, and `MonoItem`.
- Stable output types come from `crate::mir`, `crate::ty`, and `crate::mir::alloc`.
- Bridge `Tables` interns spans, types, constants, allocations, defs, instances, and static definitions.

## Control Flow

Body conversion maps each basic block, statement, terminator, local declaration, debug record, spread argument, and body span. Statement, rvalue, operand, place, and terminator conversions pattern-match rustc MIR variants and recursively convert nested operands, places, types, constants, and spans. MIR constants are interned first, then represented as type constants, unevaluated constants, zero-sized constants, or allocated values.

Allocation conversion delegates to `alloc::allocation_filter`; global allocations distinguish functions, vtables, statics, memory, and type IDs.

## Dependencies

The file depends on `rustc_middle::mir`, `rustc_middle::mono::MonoItem`, `rustc_public_bridge`, stable MIR/type definitions, stable allocation helpers, and generic conversion helpers from `convert/mod.rs`.

## Integration Points

`FnDef::body`, closure/coroutine body access, and bridge context body construction ultimately rely on these conversions to expose rustc MIR through `rustc_public`.

## Risks

The file contains unsupported or intentionally unreachable paths such as unsafe binder rvalues/projections, tail calls, coroutine terminators, false edges, false unwinds, and some overflow operator assumptions. Inline asm is partially represented through formatted text and first target selection. If rustc MIR grows, missing match arms or `todo!` branches become build or runtime failures.

## Test and Build Signals

Signals include compiling the conversion module, converting bodies with calls, drops, switches, assertions, aggregates, constants, allocations, inline asm operands, vtables, and mono items. Tests should include unsupported MIR forms where possible to confirm current panic or `todo!` behavior is understood.
