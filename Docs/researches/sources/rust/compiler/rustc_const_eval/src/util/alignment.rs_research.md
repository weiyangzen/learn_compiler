# Research: sources/rust/compiler/rustc_const_eval/src/util/alignment.rs

## Purpose

`alignment.rs` computes whether a MIR place may be less aligned than its type requires because it is projected through packed fields.

## Important APIs/Data Structures

- `place_unalignment` returns the packed ADT and effective packed alignment when a place may be underaligned.
- `most_packed_projection` scans projections for packed ADTs and returns the smallest pack alignment before any dereference.
- The helpers operate over `Place`, `HasLocalDecls`, `TyCtxt`, and `ty::TypingEnv`.

## Control Flow

`place_unalignment` asks `most_packed_projection` for the tightest packed projection. If there is none, the place is treated as normally aligned. If layout computation succeeds and the type's ABI alignment is at most the packed alignment, and the field is sized or has a slice/string unsized tail, the place is not considered underaligned. Otherwise it conservatively reports unalignment. `most_packed_projection` walks projections from the end, stops at `Deref`, filters bases with `repr(packed)`, and picks the minimum pack.

## Dependencies

The file depends on MIR place projection APIs, type layout queries, ADT `repr().pack`, and `rustc_abi::Align`.

## Integration Points

It feeds compiler checks and diagnostics that need to know when references or accesses into packed structures are potentially unaligned.

## Risks

Layout failures are treated conservatively as unaligned, which avoids accepting unsound references but may produce conservative diagnostics. Correctly stopping at `Deref` matters because a dereferenced pointer regains standard ABI alignment assumptions.

## Test/Build Signals

Signals include packed-struct UI tests, unsized-tail layout tests, and builds catching changes to MIR projection or layout APIs.
