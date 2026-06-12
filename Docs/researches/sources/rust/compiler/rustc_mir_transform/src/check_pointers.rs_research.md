# Research: sources/rust/compiler/rustc_mir_transform/src/check_pointers.rs

## Purpose
This file provides the shared machinery used by UB-check passes that instrument raw-pointer accesses, such as null and alignment checks. It finds relevant raw-pointer based places, splits MIR blocks, calls a caller-provided check builder, and inserts assertion terminators.

## Important APIs/data structures
`PointerCheck` contains the boolean success condition and failure `AssertKind`. `BorrowedFieldProjectionMode` controls whether borrows of field projections use the base pointee type or the projected field type. The generic `check_pointers` function owns the instrumentation loop, while `PointerFinder` is a `Visitor` that collects `(Place, Ty, PlaceContext)` triples.

## Control flow
`check_pointers` skips instrumentation if no panic implementation exists. It iterates blocks and statements in reverse to keep unprocessed `Location`s stable while splitting. For each statement, `PointerFinder` records indirect places whose base local has raw-pointer type, whose pointee is sized, whose context is a read/write/borrow class of interest, and whose pointee element type is not excluded. For each match, `split_block` moves the current and following statements into a new block, the caller inserts check statements into the original block, and the original block receives an `Assert` terminator that jumps to the new block on success and uses `UnwindAction::Unreachable` on failure.

## Dependencies
The file depends on MIR visitor APIs, language item lookup for panic availability, type sizing queries under `TypingEnv`, raw pointer type inspection, `IndexVec`, and tracing.

## Integration points
`CheckAlignment` and `CheckNull` are direct clients. The callback interface keeps pointer discovery and CFG surgery centralized while leaving the exact boolean computation and assertion kind to each pass.

## Risks
The visitor only handles sized pointees and intentionally ignores unsized raw-pointer uses, so coverage is incomplete by design. It checks only the base raw-pointer local of an indirect place, which matches current MIR structure but depends on deref/projection conventions. Since the inserted panic must be nounwind, callers must return assertion kinds whose panic implementations satisfy that requirement.

## Test/build signals
Unit coverage should be through client passes: raw-pointer reads, writes, drops, calls, yields, copies, moves, shared borrows, mutable borrows, excluded pointee types, arrays, and unsized pointees. MIR validation should confirm reverse-order splitting keeps control flow and source info correct.
