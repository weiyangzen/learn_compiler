# Research: sources/newlib-cygwin/include/cgen/bitset.h

## Purpose
`cgen/bitset.h` declares a compact bitset abstraction used by CGEN tooling and generated support code. The bitset is represented as a byte string with deterministic byte and bit ordering.

## Important APIs/Data Structures
The core structure is `CGEN_BITSET`, containing `unsigned length` and `char *bits`. Exported functions include `cgen_bitset_create`, `cgen_bitset_init`, `cgen_bitset_clear`, `cgen_bitset_add`, `cgen_bitset_set`, `cgen_bitset_compare`, `cgen_bitset_union`, `cgen_bitset_intersect_p`, `cgen_bitset_contains`, and `cgen_bitset_copy`.

## Control Flow
Callers create or initialize a bitset for a member count, mutate membership with add/set/clear operations, query with contains/intersection/compare, and combine sets with union. The header documents that member bits are indexed left-to-right by byte and most-significant-bit to least-significant-bit within each byte.

## Dependencies
The declarations use the legacy `PARAMS` macro style and provide `extern "C"` guards for C++ consumers. The implementation is outside this header but must honor the documented bit ordering.

## Integration Points
CGEN code can use this abstraction for register sets, instruction attributes, feature masks, or generated analysis sets where compact serialized bit order matters. C++ tooling can include it without name mangling through the guard.

## Risks
Ownership of `bits` is not expressed in the type, so callers must follow implementation allocation/free conventions. `char` signedness should not affect bit operations if implementation casts carefully. Off-by-one errors are likely because the documented member numbering maps member 6 to bit `0x02` in the first byte.

## Test/Build Signals
Useful tests should create sets of several lengths, check exact byte patterns for selected members, verify copy independence, union and intersection behavior, and compare equal/different sets across boundary bits such as 0, 7, 8, and the final valid member.
