# Research: sources/rust/library/std/src/sys/alloc/windows/tests.rs

## Purpose
Contains a focused unit test for the Windows allocator's over-alignment header representation.

## Important APIs/Data Structures
Imports `Header` and `MIN_ALIGN` from the Windows allocator module. Test `alloc_header` checks both `size_of::<Header>() <= MIN_ALIGN` and `align_of::<Header>() <= MIN_ALIGN`.

## Control Flow
The test performs compile/runtime assertions that the metadata written before an over-aligned pointer can fit in the guaranteed padding area.

## Dependencies
Depends directly on private allocator module internals and standard `size_of`/`align_of` builtins.

## Integration Points
Runs when the Windows allocator module is compiled in test mode. It protects the assumptions used by `allocate` and `dealloc` in `windows.rs`.

## Risks
The test is narrow; it does not validate pointer arithmetic, Heap API behavior, or realloc fallback. It only catches structural changes that make the header too large or too aligned.

## Test/Build Signals
Primary signal is the `alloc_header` unit test. Failure indicates the Windows over-aligned allocator metadata contract is broken.
