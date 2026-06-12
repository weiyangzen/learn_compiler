# Research: sources/rust/library/core/src/alloc/layout.rs

## Purpose
This file defines `Layout`, the core representation of allocation size and alignment constraints, plus constructors and layout-composition helpers.

## Important APIs/Data Structures
`Layout { size, align: Alignment }` guarantees power-of-two alignment and rounded-up size within `isize::MAX`. Public APIs include `from_size_align`, unsafe unchecked constructors, `size`, `align`, `alignment`, `new`, `for_value`, `for_value_raw`, `dangling_ptr`, `align_to`, `adjust_alignment_to`, `padding_needed_for`, `pad_to_align`, `repeat`, `extend`, `repeat_packed`, `extend_packed`, and `array`. `LayoutError` and deprecated `LayoutErr` represent invalid parameters.

## Control Flow
Safe constructors validate alignment and maximum rounded size. Helper arithmetic uses unchecked intrinsics only after invariant reasoning. Composition methods calculate padding, offsets, repeated strides, or total array sizes, then route back through checked or unchecked constructors as appropriate.

## Dependencies
It depends on `Error`, unchecked arithmetic intrinsics, `Alignment`, `SizedTypeProperties`, `NonNull`, `assert_unsafe_precondition`, `fmt`, and `mem`.

## Integration Points
Allocators, collections, pointer APIs, and type layout queries rely on this type. `alloc/global.rs` and `alloc/mod.rs` expose and consume it.

## Risks
The file warns that small changes can affect compile-time performance due to heavy monomorphization. Incorrect unchecked arithmetic or invariant reasoning can lead to allocation UB. Unsafe constructors require callers to uphold all layout constraints.

## Test/Build Signals
No local tests are present here. Signals include core/alloc layout tests, const-eval tests, doctests, and performance checks for compile-time impact.
