# Research: sources/llvm-project/polly/lib/External/isl/include/isl/aff_type.h

## Purpose
`aff_type.h` provides forward declarations and list-type declarations for isl affine-family objects. It separates type availability from the full function declarations in `aff.h`.

## Important APIs/Data Structures
The header declares opaque structs and typedefs for `isl_aff`, `isl_pw_aff`, `isl_union_pw_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_union_pw_multi_aff`, `isl_multi_pw_aff`, and `isl_multi_union_pw_aff`. It uses `__isl_subclass` annotations to describe relationships among affine, piecewise, multi, and union variants. It declares list types for `aff`, `pw_aff`, `union_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff`.

## Control Flow
There is no runtime flow. The header is guarded by `ISL_AFF_TYPE_H`, includes `isl/list.h`, opens C linkage for C++ consumers, declares types and list macros, then closes the guard.

## Dependencies
It depends on `isl/list.h` for list declaration macros and on isl annotation macros such as `__isl_subclass` and `__isl_export` being available through included infrastructure.

## Integration Points
Other public headers include this file when they need affine pointer types without pulling in all affine APIs. It is used by constraints, AST build, set/map APIs, and generated C++ bindings.

## Risks
Subclass annotations must match generated bindings and implementation inheritance assumptions. Adding a new affine-family type requires coordinated list and API declarations elsewhere.

## Test/Build Signals
Successful compilation of headers that forward-reference affine types is the main signal. Binding generation can also reveal incorrect subclass or list declarations.
