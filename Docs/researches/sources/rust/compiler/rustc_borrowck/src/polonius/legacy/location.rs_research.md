# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/location.rs

## Purpose
This file maps MIR `Location` values into compact legacy Polonius point indices. It distinguishes each statement/terminator start point from its midpoint so Polonius facts can represent effects before and after a statement-like operation.

## Important APIs/Data Structures
- `PoloniusLocationTable` stores total point count and block starting offsets.
- `LocationIndex` is a newtype index implementing `Atom` elsewhere.
- `RichLocation::{Start, Mid}` recovers human-readable point kind plus MIR `Location`.
- `start_index`, `mid_index`, `all_points`, `to_rich_location`, and `to_location` are the core mapping APIs.

## Control Flow
`new` walks basic blocks and allocates `(statements.len() + 1) * 2` points per block, covering statements plus the terminator location. Start index is block offset plus `statement_index * 2`; midpoint is the next index. Reverse mapping linearly finds the last block offset not greater than the point index, then divides by two and checks parity to classify start versus mid.

## Dependencies
The file depends on MIR `Body`, `BasicBlock`, `Location`, `IndexVec`, and tracing for debug output.

## Integration Points
All legacy Polonius fact emitters use this table to encode points. `facts.rs` uses it to render `LocationIndex` in fact dumps. `lib.rs` creates one table per body during borrowck collection and passes it into type checking, NLL computation, and optional consumer facts.

## Risks
The midpoint model is described as a workaround for insufficient position granularity in outlives relations, so changing it affects all legacy Polonius semantics. Reverse lookup is linear over blocks; acceptable for debugging/fact writing but potentially costly for huge bodies if used heavily. The table assumes each block’s terminator is represented at `statement_index == statements.len()`.

## Test/Build Signals
`-Znll-facts` outputs involving `RichLocation` and legacy Polonius CFG facts are direct signals. Any change in point allocation would produce widespread fact-dump diffs.
