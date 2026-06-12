# Research: sources/llvm-project/polly/lib/External/isl/include/isl/stride_info.h

## Purpose
`stride_info.h` declares a compact API for describing the stride and affine offset of a set dimension. It is used by set analysis to expose residue/stride information.

## Important APIs/Data Structures
The main type is opaque `isl_stride_info`. APIs include context access, owned stride value retrieval through `isl_stride_info_get_stride`, owned affine offset retrieval through `isl_stride_info_get_offset`, copy, and free.

## Control Flow
Callers typically obtain `isl_stride_info` from `isl_set_get_stride_info`, inspect the stride and offset, then free the info object. The object itself is immutable from this API's perspective.

## Dependencies
It includes `val_type.h` and `aff_type.h`, and uses `isl_ctx`, `isl_val`, and `isl_aff`.

## Integration Points
`set.h` includes this header and exposes stride-related helpers. The offset being an affine expression connects stride facts back to the affine layer.

## Risks
The returned stride and offset are owned objects and must be freed. Stride information may depend on simplification quality of the source set. Callers must handle null returns for errors or unavailable stride facts.

## Test/Build Signals
Tests should construct sets with fixed residue classes, retrieve stride info, verify stride and offset values, cover unconstrained dimensions, and check copy/free behavior.
