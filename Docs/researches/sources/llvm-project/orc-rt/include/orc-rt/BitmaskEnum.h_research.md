# Research: sources/llvm-project/orc-rt/include/orc-rt/BitmaskEnum.h

## Purpose
Provides opt-in bitwise operators for enum types that represent masks.

## Important APIs/Data Structures
Defines `ORC_RT_MARK_AS_BITMASK_ENUM`, `ORC_RT_DECLARE_ENUM_AS_BITMASK`, traits `is_bitmask_enum`, `largest_bitmask_enum_bit`, `bitmask_enum_mask`, `bitmask_enum_to_underlying`, and overloaded `~`, `|`, `&`, `^`, and assignment variants.

## Control Flow
Template SFINAE enables operators only for marked enums. Operators convert to the underlying type, assert values are within the computed mask, perform bitwise operations, and cast back.

## Dependencies
Depends on `Math.h`, `bit.h`, `<cassert>`, and `<type_traits>`.

## Integration Points
Used by `MemoryFlags.h` for `MemProt`; available for other ORC-RT enum flag types.

## Risks
Enums must be non-negative and declare the largest individual bit correctly; otherwise assertions trigger or masks are wrong. Typo in assertion text says "langest".

## Test/Build Signals
Template instantiation through `MemProt` is the main build signal. Unit tests should cover combined flag operators and invalid largest-bit declarations in debug builds.
