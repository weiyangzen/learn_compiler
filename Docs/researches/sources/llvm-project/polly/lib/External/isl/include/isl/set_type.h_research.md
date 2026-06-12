# Research: sources/llvm-project/polly/lib/External/isl/include/isl/set_type.h

## Purpose
`set_type.h` is a compatibility type header for set declarations. In this copy of isl, it delegates to `map_type.h`, where `isl_basic_set` and `isl_set` are forward-declared.

## Important APIs/Data Structures
The header does not declare new structures directly. By including `map_type.h`, it exposes `isl_basic_set`, `isl_set`, their subclass annotations, and related list type/function declarations available there.

## Control Flow
There is no runtime flow. The file exists to provide a stable include path for APIs that conceptually need set types.

## Dependencies
It includes only `isl/map_type.h`.

## Integration Points
Headers such as `lp.h`, `local_space.h`, `polynomial.h`, `schedule.h`, and `schedule_node.h` include set type declarations through this file instead of depending on the full `set.h` API.

## Risks
Because the actual declarations are in `map_type.h`, changes there affect all users of `set_type.h`. Consumers expecting full set APIs must include `set.h`, not this type-only wrapper.

## Test/Build Signals
Standalone inclusion tests should verify `isl_set` and `isl_basic_set` pointer declarations compile. Include-order tests with `map_type.h` and `set.h` should produce no duplicate declarations.
