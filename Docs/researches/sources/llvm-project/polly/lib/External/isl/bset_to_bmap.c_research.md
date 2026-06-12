# Research: sources/llvm-project/polly/lib/External/isl/bset_to_bmap.c

## Purpose
This helper treats an `isl_basic_set` as an `isl_basic_map` so map-oriented internal code can operate on basic sets.

## Important APIs/data structures
It includes `isl/map_type.h` and defines `bset_to_bmap(__isl_take isl_basic_set *bset)`, returning an `isl_basic_map *` by cast.

## Control flow
The implementation is a direct cast with ownership transfer; no runtime decisions are made.

## Dependencies
It depends on isl's internal typedef/layout equivalence between basic sets and basic maps.

## Integration points
This file pairs with `bset_from_bmap.c` in internal template reuse around set/map operations.

## Risks
The cast bypasses type safety and is valid only under current isl internals. Misuse with non-basic-set objects would corrupt ownership and type expectations.

## Test/build signals
Successful compilation with `isl/map_type.h` and passing set/map conversion tests indicate the helper remains compatible.
