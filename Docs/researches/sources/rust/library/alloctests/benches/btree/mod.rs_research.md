# Research: sources/rust/library/alloctests/benches/btree/mod.rs

## Purpose

`btree/mod.rs` is the small module aggregator for B-tree benchmarks. It exposes the map and set benchmark modules to the `allocbenches` harness.

## Important APIs/Data Structures

- `mod map;`
- `mod set;`

## Control Flow

There is no runtime control flow in this file. Compilation of the parent benchmark module recursively includes `map.rs` and `set.rs`, registering their `#[bench]` functions with the test benchmark harness.

## Dependencies

The file depends only on sibling modules `map.rs` and `set.rs`.

## Integration Points

`benches/lib.rs` declares `mod btree;`, which loads this file. This keeps BTreeMap and BTreeSet benchmark groups under one namespace.

## Risks

Removing either module declaration silently drops a benchmark family from `allocbenches`. Adding a new B-tree benchmark file requires updating this aggregator because bench auto-discovery is not used here.

## Test/Build Signals

Signals include the `allocbenches` target compiling with both B-tree benchmark modules and benchmark listing/execution showing map and set benchmark names.
