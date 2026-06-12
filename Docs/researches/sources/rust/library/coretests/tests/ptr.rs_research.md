# Research: sources/rust/library/coretests/tests/ptr.rs

## Purpose
This file is a broad conformance and regression suite for raw pointer, `NonNull`, pointer metadata, alignment, memory copy/swap, provenance-preserving address manipulation, and const pointer APIs.

## Important APIs/Data Structures
It imports `RefCell`, `Freeze`, `MaybeUninit`, `NonZero`, `core::ptr`, `core::ptr::*`, and formatting traits. APIs under test include `slice_from_raw_parts`, `null`, `null_mut`, `is_null`, `as_ref`, `as_mut`, `offset`, `offset_from`, `copy`, `copy_nonoverlapping`, `swap`, `swap_nonoverlapping`, `write_bytes`, `write_unaligned`, `NonNull::new`, `NonNull::from_raw_parts`, pointer metadata APIs, `DynMetadata`, `Pointee`, `from_raw_parts`, `from_raw_parts_mut`, `without_provenance`, `map_addr`, `addr`, `is_aligned_to`, array pointer slice conversion, and pointer defaults.

## Control Flow
Tests are independent and mix safe assertions with carefully scoped unsafe blocks. Early tests cover raw memory access, pointer arithmetic, null handling for thin and wide pointers, and memory setting. Middle tests stress alignment algorithms, metadata extraction for slices, extern types, trait objects, and a local `ThinBox` built on metadata APIs. Later tests check tagged pointers that preserve provenance, untyped copy/swap behavior even through invalid typed views, const copy/swap of pointers, null array-to-slice conversion, const metadata/raw-parts APIs, and default null initialization.

## Dependencies
The file depends on allocation (`Box`, `Vec`), thread-local `RefCell`, platform cfgs such as Unix for variadic function pointer tests, pointer width cfgs, allocator APIs inside `ThinBox`, and Miri cfg adjustments for implementation-sensitive checks.

## Integration Points
This suite exercises core pointer APIs used by slice construction, trait objects, allocation abstractions, unsafe libraries, and const evaluation. It also validates metadata bounds expected by compiler-generated `Pointee` implementations.

## Risks
The main risks are unsafe-code soundness and implementation sensitivity. Alignment and metadata tests can expose backend or target differences; untyped copy/swap tests guard against accidental validity checks through typed pointers; tagged pointer logic depends on alignment-derived low bits and provenance-preserving address mapping.

## Test/Build Signals
Passing tests indicate pointer APIs compile and behave in runtime and const contexts, expected panic behavior for invalid alignment occurs, metadata layouts are coherent, and unsafe memory primitives preserve pointer values and byte contents as expected.
