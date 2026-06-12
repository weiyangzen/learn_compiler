# Research: sources/llvm-project/polly/lib/External/isl/include/isl/multi.h

## Purpose
`multi.h` declares macro families for typed `isl_multi_<BASE>` objects: vectors of same-kind isl expressions or values over a shared space. It is a declaration generator for common operations across multi-affine, multi-value, multi-id, and related object families.

## Important APIs/Data Structures
The file defines macros such as `ISL_DECLARE_MULTI`, `ISL_DECLARE_MULTI_IDENTITY`, `ISL_DECLARE_MULTI_ARITH`, `ISL_DECLARE_MULTI_MIN_MAX`, `ISL_DECLARE_MULTI_DIMS`, `ISL_DECLARE_MULTI_DIM_ID`, `ISL_DECLARE_MULTI_TUPLE_ID`, and domain/bind/param variants. Generated APIs include context/space/list access, construction from lists, copy/free, equality, size, indexed get/set, range products/factors, parameter alignment, identity/zero construction, arithmetic, min/max, dimension operations, id/name management, tuple-id management, products/splices, binding, parameter involvement, and domain reversal.

## Control Flow
This header does not implement runtime behavior. Client headers instantiate specific macro groups for their base type. At runtime, generated functions follow the usual isl style: transformations consume the `isl_multi_<BASE>` and return an owned replacement, while queries keep inputs.

## Dependencies
It includes `val_type.h`, `space_type.h`, `list.h`, and `set_type.h`. It also references `isl_space`, `isl_<BASE>_list`, `isl_val`, `isl_multi_val`, `isl_id`, `isl_id_list`, `isl_multi_id`, `isl_set`, and dimension type enums.

## Integration Points
The multi layer is used by map/set preimage and bound APIs, schedule partial schedules (`isl_multi_union_pw_aff`), point conversion to `isl_multi_val`, and polynomial/affine APIs that operate on vector-valued expressions. It relies on list declarations from `list.h`.

## Risks
Macro selection determines the exposed API; omitting a required macro group for a base type can leave expected functions undeclared. Space compatibility is central for arithmetic, products, and splicing. Generated overload annotations also affect language bindings and C++ consumers.

## Test/Build Signals
Build tests should instantiate representative multi types and ensure declarations match implementations. Runtime coverage should include list conversion, size/indexing, arithmetic, space alignment, range products, dimension insertion/drop, tuple-id operations, and domain binding for concrete multi object families.
