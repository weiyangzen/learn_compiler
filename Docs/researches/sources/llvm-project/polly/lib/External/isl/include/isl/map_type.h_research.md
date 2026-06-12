# Research: sources/llvm-project/polly/lib/External/isl/include/isl/map_type.h

## Purpose
`map_type.h` supplies forward declarations and list type declarations for map and set families. It lets headers refer to `isl_basic_map`, `isl_map`, `isl_basic_set`, and `isl_set` without pulling in the full operational APIs.

## Important APIs/Data Structures
The file declares `isl_basic_map` as a subclass of `isl_map`, `isl_map` as a subclass of `isl_union_map`, `isl_basic_set` as a subclass of `isl_set`, and `isl_set` as a subclass of `isl_union_set`. It declares list types for basic maps, maps, basic sets, and sets, and emits list functions for `basic_set`, exported `set`, and `set` read-from-string.

## Control Flow
There is no runtime control flow. The header is used by the compiler to establish opaque type relationships and generated list API prototypes before full headers are included.

## Dependencies
It includes `isl/ctx.h` and `isl/list.h`. It depends on subclass/export annotations from the isl context headers and on list macros for container declarations.

## Integration Points
Most map and set APIs include or rely on this header. It is especially useful for avoiding circular includes between `set.h`, `map.h`, and type-only headers that need to mention both object families.

## Risks
Preprocessor guards around `isl_basic_set` and `isl_set` prevent duplicate declarations, but inconsistent include ordering could still expose mismatched assumptions if another header changes those guards. The subclass annotations are important for generated bindings and static checks.

## Test/Build Signals
Build signals include successful standalone inclusion from C and C++, successful generation of list APIs, and no duplicate typedef warnings under varied include orders with `set.h`, `map.h`, and union type headers.
