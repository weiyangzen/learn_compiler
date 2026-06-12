# Research: sources/rust/compiler/rustc_middle/src/middle/deduced_param_attrs.rs

## Purpose
This file models parameter attributes deduced from MIR body usage, such as whether an indirectly passed parameter can be treated as read-only or non-capturing for optimization.

## Important APIs/Data Structures
`UsageSummary` is a `u8` bitflag set with `DROP`, `SHARED_BORROW`, `MUTATE`, and `CAPTURE`. `DeducedParamAttrs` wraps a `UsageSummary`. `is_default` reports whether no optimization-relevant attribute has been deduced. `read_only` and `captures_none` interpret usage bits in combination with type properties.

## Control Flow
`read_only` rejects parameters that are mutated, dropped when their type needs drop, or shared-borrowed when their type is not `Freeze`; otherwise it returns true. `captures_none` rejects explicit captures and drops of types that need drop. Both methods query type properties with `TyCtxt` and `TypingEnv`.

## Dependencies
The file depends on `crate::ty::{Ty, TyCtxt, TypingEnv}` for type predicates, and on rustc encoding/stable-hashing derives so deduced attributes can be stored in metadata.

## Integration Points
MIR analysis computes these attributes and stores them in crate metadata. Downstream crates and codegen can use the results for direct-call optimization decisions such as readonly and captures-none attributes.

## Risks
The semantics depend on conservative usage classification. Missing a mutation or capture could lead to unsound optimization. Conversely, over-marking `DROP`, `SHARED_BORROW`, `MUTATE`, or `CAPTURE` loses optimization opportunities. `is_default` relies on the meaning that default usage contains both `MUTATE` and `CAPTURE`.

## Test/Build Signals
Serialization derives support metadata round trips. Optimization/codegen tests should cover by-value and indirect parameters, drop types, `Freeze` versus interior mutability, shared borrows, mutations, captures, and downstream-crate use of metadata.
