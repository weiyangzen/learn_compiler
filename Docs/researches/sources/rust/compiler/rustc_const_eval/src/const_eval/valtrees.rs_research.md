# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/valtrees.rs

## Purpose
This file converts evaluated constants between interpreter memory/`ConstValue` and `ty::ValTree`, the canonical tree form used for type-level constants and structural matching.

## Important APIs/Data Structures
- `const_to_valtree_inner` recursively encodes a memory place into a `ValTree`.
- `branches` encodes tuple/ADT fields and prepends enum variant indices.
- `slice_branches` encodes arrays, slices, and strings.
- `eval_to_valtree` evaluates a `GlobalId` to an allocation and converts it.
- `valtree_to_const_value` reconstructs MIR `ConstValue` from a typed `ValTree`.
- `create_valtree_place`, `reconstruct_place_meta`, `valtree_to_ref`, and `valtree_into_mplace` allocate and populate interpreter memory from a tree.

## Control Flow
Evaluation-to-tree first runs the raw allocation query, builds a read-only const-value context that cannot access mutable globals, converts the allocation to a place, and recursively walks by type kind. Scalars become leaves, arrays/slices/strings and tuples/ADTs become branch lists, references dereference and encode the pointee, enum branches include the variant index, and unsupported types return `ValTreeCreationError`. Tree-to-constant uses scalar fast paths, reference reconstruction through an allocated pointee, scalar tuple/struct optimization for single non-ZST fields, and otherwise allocates a place, recursively writes tree branches into fields/elements, interns the allocation, and normalizes via `op_to_const`.

## Dependencies
The file depends on `eval_queries::{mk_eval_cx_to_read_const_val, op_to_const}`, `CompileTimeInterpCx`, interpreter allocation/projection/interning APIs, `VALTREE_MAX_NODES`, `LayoutCx`, `TyKind`, and `ValTreeCreationError`.

## Integration Points
`const_eval/mod.rs` re-exports `eval_to_valtree` and `valtree_to_const_value`. Const generics and pattern infrastructure consume these conversions through rustc queries. The read-only context policy aligns with const matching soundness by rejecting mutable global memory.

## Risks
Valtrees cannot represent all Rust values: function pointers, trait objects, unions, aliases, closures, many generic/placeholder/error types, and wide raw pointers are rejected. Node overflow protects the compiler from huge type-level constants. Unsized metadata reconstruction walks structural tails and has a FIXME for missing normalization. Several reconstruction paths use `unwrap`, relying on previous validation and supported-type invariants.

## Test/Build Signals
Signals include const-generic structural equality tests, valtree overflow, arrays/slices/strings, enum variants, references, raw integer-like pointers, ZSTs, scalar struct optimization, and unsupported-type errors. Debug assertions check PostAnalysis typing mode for evaluation.
