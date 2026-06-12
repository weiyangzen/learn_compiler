# Research: sources/rust/compiler/rustc_transmute/src/layout/tree.rs

## Purpose
This file implements a tree representation of type layouts before conversion to DFAs. It can describe sequences, alternatives, definition visibility/safety markers, references, and byte validity ranges.

## Important APIs/Data Structures
`Tree<D, R, T>` has variants `Seq`, `Alt`, `Def`, `Ref`, and `Byte`. `Endian` controls byte order for numeric validity layouts. Under the `rustc` feature, `Tree<Def, Region, Ty>::from_ty` converts rustc types into layout trees.

## Control Flow
Pure constructors build unit, uninhabited, bool, byte, char, nonzero, numeric, padding, sequence, and alternative trees. `prune` removes definition nodes and can reject branches whose definitions match a predicate. Rustc conversion obtains type layouts, dispatches by `TyKind`, builds structs/tuples/enums/unions in memory order, inserts padding, encodes tags, and preserves reference region/type metadata.

## Dependencies
The pure portion depends on `Byte`, `Reference`, and the layout traits. The rustc portion depends on `rustc_abi` layout shapes, variants, tags, sizes, `LayoutCx`, `TyCtxt`, and helper `layout_of`.

## Integration Points
`maybe_transmutable` first works on `Tree` values so it can prune source and destination definitions based on safety assumptions, then converts to `Dfa`. The rustc integration is the bridge from actual compiler `Ty` values to the algorithmic layout language.

## Risks
The code supports a deliberate subset of rustc layouts; unsupported types return `NotYetSupported`. Enum tag/niche handling and padding insertion must match rustc layout exactly or transmute answers become unsound. Field type lookup avoids region erasure because later conditions may need lifetimes.

## Test/Build Signals
`layout/tree/tests.rs` validates pruning behavior. `maybe_transmutable/tests.rs` indirectly validates tree layouts for bool, char, nonzero, uninit, alternation, and safety invariants.
