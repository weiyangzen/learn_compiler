# Research: sources/rust-clippy/clippy_lints/src/pass_by_ref_or_value.rs

## Purpose
Reports function parameters that are inefficiently passed by reference or by value based on copy-ness, size, ABI, visibility, and lifetime constraints.

## Important APIs/Data Structures
Defines `LARGE_TYPES_PASSED_BY_VALUE`, `TRIVIALLY_COPY_PASS_BY_REF`, and `PassByRefOrValue`. Configuration fields are `ref_min_size`, `value_max_size`, and `avoid_breaking_exported_api`.

## Control Flow
`check_poly_fn` skips exported APIs when configured, computes the polymorphic function signature, gathers output lifetimes, and examines each parameter. Shared references to small `Copy` values are suggested by value unless lifetime/raw-pointer constraints apply; large `Copy` ADTs/arrays/tuples by value are suggested by reference.

## Dependencies
Uses target pointer width, `LayoutOf`, `is_copy`, lifetime-region traversal, ABI checks, HIR function kinds, inline/proc-macro attributes, visibility data, and diagnostic suggestions.

## Integration Points
Late lint pass over trait items and functions. It skips closures, non-Rust ABI item functions, always-inline functions, trait impls, and trait declarations where needed.

## Risks
This lint is target-dependent and can be API-breaking, hence visibility/config checks. Lifetime analysis can still be conservative around returned references.

## Test/Build Signals
Tests should cover target-size limits, exported API config, returned reference lifetimes, raw pointer creation, mutable parameters, self parameters, trait and impl methods, non-Rust ABI, and large `Copy` types.
