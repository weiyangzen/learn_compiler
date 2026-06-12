# Research: sources/rust/library/alloc/src/boxed.rs

## Purpose
This file implements `Box<T, A>`, the uniquely owning heap pointer for the `alloc` crate. It defines the core allocation, initialization, raw-pointer conversion, pinning, unsizing, trait forwarding, and deallocation behavior for boxes, including allocator-parametric and unsized forms.

## Important APIs and Data Structures
`Box<T: ?Sized, A: Allocator = Global>` is a lang item stored as `Unique<T>` plus allocator `A`; the declaration is explicitly compiler-synchronized. The module also re-exports unstable `ThinBox` and delegates conversion and iterator impls to sibling modules `convert`, `iter`, and `thin`.

Construction APIs include `Box::new`, `new_uninit`, `new_zeroed`, `pin`, fallible `try_new*` variants, allocator-specific `new_in`, `try_new_in`, `new_uninit_in`, `try_new_uninit_in`, `new_zeroed_in`, `try_new_zeroed_in`, and `pin_in`. Slice construction APIs include `new_uninit_slice`, `new_zeroed_slice`, fallible forms, allocator-specific slice forms, and `into_array`.

Initialization APIs include `Box<MaybeUninit<T>>::assume_init`, `Box::write`, and `Box<[MaybeUninit<T>]>::assume_init`. Raw APIs include `from_raw`, `from_non_null`, `into_raw`, `into_non_null`, allocator-carrying `from_raw_in`, `from_non_null_in`, `into_raw_with_allocator`, `into_non_null_with_allocator`, `as_ptr`, `as_mut_ptr`, `allocator`, `leak`, and `into_pin`.

Trait impls cover `Drop`, `Default`, `Clone`, comparison, hashing, formatting, `Deref`, `DerefMut`, `DerefPure`, function/async-function forwarding, unsizing coercions, `DispatchFromDyn` for `Global`, `Borrow`, `AsRef`, `Unpin`, coroutine/future forwarding, `Error`, and `Allocator` forwarding for boxed allocators.

## Control Flow
Sized construction allocates memory, writes or defers initialization, and transmutes or converts raw pointers into `Box`. Zero-sized values use dangling non-null aligned pointers rather than heap allocation. Fallible constructors return `AllocError`; infallible constructors call `handle_alloc_error`.

Slice constructors compute array layouts through `RawVec` or `Layout::array`, allocate capacity, and reinterpret it as boxed slices of `MaybeUninit<T>`. `clone_from_ref_in` allocates a layout for an unsized source, installs a deallocation guard, clones into uninitialized memory, then forgets the guard after successful initialization.

Raw conversion APIs transfer ownership out of or into `Box` without dropping. `into_raw` and `into_raw_with_allocator` use careful pointer extraction to satisfy Miri/Stacked Borrows aliasing expectations. `Drop` relies on the compiler to drop `T` first, then deallocates nonzero-size storage with `Layout::for_value_raw`.

Trait forwarding generally dereferences to the inner value. Callable, async callable, coroutine, future, error, and allocator impls pass operations through to `T`.

## Dependencies
The file depends on many `core` traits and primitives: borrowing, cloning to uninit, formatting, future/coroutine traits, hashing, unsizing, pinning, pointer/`Unique`, `MaybeUninit`, and layout properties. It depends on `crate::alloc::{Allocator, Global, Layout, AllocError, handle_alloc_error}`, `RawVec`, and `str::from_boxed_utf8_unchecked`.

## Integration Points
`Box` is a compiler lang item and fundamental type, so its representation and destructor behavior are coupled to rustc. It is the owned allocation primitive behind recursive data structures, trait objects, pinned heap values, boxed futures/coroutines/functions, boxed slices, boxed strings, and many collection conversions. The allocator API connects it to custom allocators while the default path uses `Global`.

## Risks
This file has a large unsafe surface. Raw pointer constructors can double-free, leak, or deallocate with the wrong allocator/layout if misused. `assume_init` is immediate UB for uninitialized contents. Layout and ABI guarantees must remain synchronized with compiler assumptions. Custom allocator support affects representation, which is why dynamic dispatch coercion is restricted to `Global`. Aliasing guarantees around `as_ptr`, `as_mut_ptr`, and raw conversion are subtle and Miri-sensitive.

## Test and Build Signals
Tests should cover allocation and deallocation for sized, unsized, slice, string, zero-sized, custom allocator, fallible allocation, and OOM paths. Miri is important for aliasing and raw-pointer APIs. Doctests cover many public examples. Compiler build signals include lang-item compatibility, boxed closure/future/coroutine dispatch, unsizing coercions, pinning behavior, and edition-specific boxed-slice `IntoIterator` behavior described in the module docs.
