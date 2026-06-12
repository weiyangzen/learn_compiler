# Research: sources/ninja/src/hash_map.h

## Purpose

Defines Ninja hash-map support for externally owned string keys represented by `StringPiece`.

## Important APIs/Data Structures

Specializes `std::hash<StringPiece>` using `rapidhash` and defines `ExternalStringHashMap<V>::Type` as `emhash8::HashMap<StringPiece, V>`.

## Control Flow

There is no runtime control flow in the header beyond the hash functor; users instantiate the alias for maps whose key bytes are owned by values or other storage.

## Dependencies

Depends on `string_piece.h`, `util.h`, `third_party/emhash/hash_table8.hpp`, and `third_party/rapidhash/rapidhash.h`.

## Integration Points

Used by state-like tables needing fast lookup by path or string pieces without copying key strings.

## Risks

The central invariant is key lifetime: `StringPiece` keys must remain valid and stable for the map lifetime. Hash behavior depends on bundled third-party implementations.

## Test/Build Signals

Compile signal is successful inclusion and instantiation; runtime confidence comes from higher-level state/parser tests using these maps.
