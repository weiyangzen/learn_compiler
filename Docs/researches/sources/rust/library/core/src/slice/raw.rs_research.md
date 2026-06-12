# Research: sources/rust/library/core/src/slice/raw.rs

## Purpose
`raw.rs` defines the free functions that construct shared and mutable slices from raw pointer inputs or single references. It is the low-level boundary between raw memory descriptions and Rust slice references.

## Important APIs/Data Structures
- `pub const unsafe fn from_raw_parts<'a, T>(data: *const T, len: usize) -> &'a [T]` creates a shared slice from a pointer and element count.
- `pub const unsafe fn from_raw_parts_mut<'a, T>(data: *mut T, len: usize) -> &'a mut [T]` creates a mutable slice from a pointer and element count.
- `pub const fn from_ref<T>(s: &T) -> &[T]` and `pub const fn from_mut<T>(s: &mut T) -> &mut [T]` delegate to array helpers to expose a single element as a length-one slice.
- `pub const unsafe fn from_ptr_range<'a, T>(Range<*const T>) -> &'a [T]` and `from_mut_ptr_range` construct slices from start/end pointer ranges.
- UB precondition checks use `ub_checks::assert_unsafe_precondition!`, alignment queries, element size, and allocation-size validation.

## Control Flow
`from_raw_parts` and `from_raw_parts_mut` first assert language UB preconditions when UB checks are enabled: the pointer must be aligned and non-null, and `len * size_of::<T>()` must fit within the permitted allocation size. They then call `ptr::slice_from_raw_parts` or `ptr::slice_from_raw_parts_mut` and immediately dereference the raw slice pointer into a reference.

The reference helpers simply forward to `array::from_ref` and `array::from_mut`. The pointer-range constructors compute the element distance from `range.start` to `range.end` with `offset_from_unsigned` and delegate to the corresponding raw-parts constructor.

## Dependencies
- Uses `crate::ptr` for raw slice pointer construction and `crate::array` for single-reference slice helpers.
- Uses `crate::ops::Range` for pointer-range APIs.
- Uses `crate::ub_checks` to encode unsafe preconditions for debug/runtime UB checking.
- Depends on core layout primitives `size_of::<T>()` and `align_of::<T>()` through the UB-check expressions.

## Integration Points
- Re-exported by `slice::mod` as `slice::from_raw_parts`, `slice::from_raw_parts_mut`, `slice::from_ref`, `slice::from_mut`, and unstable pointer-range constructors.
- Used internally by many slice methods that split, cast, or rebuild slices from pointers after proving bounds and aliasing conditions.
- Important for FFI callers that receive raw pointer plus length pairs, especially because null pointers are not valid even for zero-length slices.
- The pointer-range APIs integrate with `[T]::as_ptr_range` and `[T]::as_mut_ptr_range`.

## Risks
- These functions are unsafe because they can create references with invalid provenance, alignment, initialization, lifetime, or aliasing if callers violate the documented contract.
- Zero-length and ZST slices still require non-null aligned pointers; accepting C/C++ null empty buffers without a guard is undefined behavior.
- Mutable construction requires exclusive access for the returned lifetime, so accidental aliasing through other raw pointers is unsound.
- `from_ptr_range` and `from_mut_ptr_range` require same-allocation ordered ranges and panic for ZSTs through `offset_from_unsigned` semantics; callers cannot treat arbitrary equal pointers as a safe range.

## Test/Build Signals
- There are no local tests; coverage comes from slice API doctests, FFI examples, const tests for raw slice constructors, Miri, and UB-checking builds.
- Important cases include zero-length slices using `NonNull::dangling`, rejected/null invalid pointers under UB checks, oversized lengths, misalignment, mutable aliasing tests under Miri, and pointer ranges produced by slice pointer-range methods.
- Const-stability attributes require these constructors to keep working in const contexts according to their feature gates.
