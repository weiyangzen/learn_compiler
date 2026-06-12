# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/facts.rs

## Purpose
This file adapts rustc borrowck IDs to `polonius_engine` fact types and serializes legacy Polonius facts to `.facts` files. It is the type and IO bridge between rustc internals and the legacy Polonius datalog engine.

## Important APIs/Data Structures
- `RustcFacts` implements `polonius_engine::FactTypes`.
- `PoloniusOutput = Output<RustcFacts>` and `PoloniusFacts = AllFacts<RustcFacts>`.
- `PoloniusRegionVid` wraps `RegionVid` so it can implement `Atom`.
- `PoloniusFactsExt::enabled` checks whether facts are needed for `-Znll-facts` or legacy Polonius.
- `PoloniusFactsExt::write_to_dir` writes every supported fact relation to a named `.facts` file.
- `FactWriter`, `FactRow`, and `FactCell` implement tab-separated row serialization, with rich location rendering.

## Control Flow
Fact collection modules populate `AllFacts<RustcFacts>`. If dumping is requested, `write_to_dir` creates the destination directory, instantiates a `FactWriter`, and writes each relation via a macro that maps fields to `<field>.facts`. Each row is serialized by arity-specific `FactRow` impls, and each cell formats through `FactCell`, allowing `LocationIndex` to render as `RichLocation`.

## Dependencies
The file depends on `polonius_engine::{AllFacts, Atom, Output}`, rustc index newtypes, MIR `Local`, `RegionVid`, `MovePathIndex`, `BorrowIndex`, `PoloniusLocationTable`, and buffered file creation.

## Integration Points
`nll.rs` writes fact directories through `PoloniusFactsExt::write_to_dir`. `polonius/legacy/mod.rs` and its submodules populate the same `PoloniusFacts`. `lib.rs` exposes optional input/output facts to compiler consumers through `BodyWithBorrowckFacts`.

## Risks
Fact filenames and row formatting are external contracts for tests and tooling. `PoloniusRegionVid` assumes `RegionVid` indices can be losslessly mapped to a newtype. Adding/removing relations in `polonius_engine::AllFacts` requires updating the write macro if dumps should include them. The writer uses debug formatting, so display changes in index types can affect golden outputs.

## Test/Build Signals
`-Znll-facts` dump tests are primary. Build breaks would occur if `FactTypes` associated types or `AllFacts` field names change. Consumer API tests can catch mismatches in `PoloniusFacts` and `PoloniusOutput` typing.
