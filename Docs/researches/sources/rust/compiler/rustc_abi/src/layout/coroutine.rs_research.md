# Research: sources/rust/compiler/rustc_abi/src/layout/coroutine.rs

## Purpose
`layout/coroutine.rs` computes layouts for coroutine state machines. It separates always-present prefix fields from saved locals that may overlap between suspension variants, then builds a multi-variant `LayoutData` with a direct discriminant tag.

## Important APIs/Data Structures
The internal enum `SavedLocalEligibility` records whether a saved local is unassigned, assigned to one variant, or ineligible for overlap with an optional promoted prefix field index. The main functions are `coroutine_saved_local_eligibility` and `layout`.

## Control Flow
Eligibility first assigns locals seen in exactly one variant and marks locals used by multiple variants as ineligible. It then scans the storage-conflict matrix; conflicting locals in different variants force one local into the prefix using a greedy conflict-count heuristic. If fewer than two variants use overlap-eligible locals, all locals are promoted.

The layout function appends the tag and promoted locals to the prefix, computes the prefix with `univariant`, splits outer fields from promoted fields, then lays out each variant with prefix size/alignment. It stitches promoted and variant-only fields back into per-variant field order and computes the final size, alignment, variants, and direct tag encoding.

## Dependencies
This module depends on `BitMatrix`, `DenseBitSet`, `IndexSlice`, `IndexVec`, `LayoutCalculator`, `LayoutData`, `ReprOptions`, `StructKind`, `Scalar`, `Integer`, `Primitive`, `Variants`, and `TagEncoding`.

## Integration Points
It is called by `LayoutCalculator::coroutine` in `layout.rs`. It integrates MIR coroutine liveness/storage-conflict information with the general struct layout engine.

## Risks
The greedy overlap heuristic may not produce a globally minimal layout, though comments say it performs well in practice. Incorrect promoted-field stitching can break field offsets. The final layout deliberately suppresses niches because aliased coroutine fields can make discriminant reads violate aliasing assumptions.

## Test/Build Signals
Signals come from compiler coroutine/generator layout tests, Miri aliasing-sensitive tests, and codegen behavior for coroutine state machines. Debug and trace logging expose assignment and prefix layout details.
