# Research: sources/llvm-project/orc-rt/include/orc-rt/MemoryFlags.h

## Purpose
Defines memory protection and lifetime flags plus a compact allocation-group key.

## Important APIs/Data Structures
Important types are `MemProt`, `MemLifetime`, `AllocGroup`, `detail::AllocGroupInternals`, and `AllocGroupSmallMap<T>`. `MemProt` is marked as a bitmask enum.

## Control Flow
`AllocGroup` packs memory protection and lifetime into a small integer id, then exposes comparisons and accessors. `AllocGroupSmallMap` maintains a sorted vector and uses lower-bound lookup/insertion.

## Dependencies
Depends on `BitmaskEnum.h`, `bit.h`, `<algorithm>`, `<utility>`, and `<vector>`.

## Integration Points
Used by memory-map services and SPS serialization to group segments by protection/lifetime when allocating or finalizing memory.

## Risks
`AllocGroup` reserves one lifetime bit, so adding more than two `MemLifetime` values requires changing packing. `AllocGroupSmallMap` lacks const iterators and is optimized for small sets, not large maps.

## Test/Build Signals
Tests should cover bitmask combinations, packed/unpacked `AllocGroup` round trips, ordering, and map insertion lookup.
