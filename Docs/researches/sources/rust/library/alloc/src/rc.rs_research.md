# Research: sources/rust/library/alloc/src/rc.rs

## Purpose

This file implements single-threaded reference-counted ownership for `alloc`: `Rc<T, A>`, `Weak<T, A>`, and unstable `UniqueRc<T, A>`. It provides shared ownership, weak non-owning references, raw pointer round trips, allocator-parameterized constructors, clone-on-write mutation, unsized/slice/string conversions, downcasting, and initialization helpers.

The design is intentionally non-atomic. `Rc`, `Weak`, and `UniqueRc` all have negative `Send`/`Sync` impls, making them single-threaded even when the payload might otherwise be shareable.

## Important APIs/Data Structures

- `RcInner<T: ?Sized>` is `repr(C, align(2))` and stores `strong: Cell<usize>`, `weak: Cell<usize>`, and `value: T`.
- `Rc<T, A = Global>` stores `ptr: NonNull<RcInner<T>>`, `phantom: PhantomData<RcInner<T>>`, and allocator `A`.
- `Weak<T, A = Global>` stores a possibly dangling `NonNull<RcInner<T>>` plus allocator `A`; `Weak::new` uses a `usize::MAX` sentinel.
- `UniqueRc<T, A = Global>` is an unstable uniquely owned reference-counted allocation with mutable access before conversion into `Rc`.
- Helper traits and types include `RcInnerPtr` for count operations, `WeakInner` for count-only access after value drop, `RcFromSlice`, `ToRcSlice`, and `UniqueRcUninit` for panic-safe initialization/cloning of possibly unsized values.
- Constructors cover `new`, `try_new`, `new_in`, `try_new_in`, `new_cyclic`, `new_cyclic_in`, `new_uninit`, `new_zeroed`, slice variants, and `pin`/`pin_in`.
- Ownership/count APIs include `clone`, `drop`, `downgrade`, `upgrade`, `strong_count`, `weak_count`, `try_unwrap`, `into_inner`, `get_mut`, `get_mut_unchecked`, `make_mut`, and `unwrap_or_clone`.
- Raw APIs include `into_raw`, `from_raw`, `as_ptr`, strong-count increment/decrement, and allocator-carrying raw variants.

## Control Flow

`Rc::new` allocates an `RcInner` with strong count 1 and weak count 1. The weak count includes the implicit weak reference collectively owned by all strong references; it keeps the allocation alive while the value is being dropped.

`Rc::clone` increments the strong count and returns another pointer to the same allocation. `Rc::drop` decrements strong; when it reaches zero, `drop_slow` constructs a temporary `Weak` to ensure allocation cleanup and drops the payload in place. Later, `Weak::drop` decrements weak and deallocates when weak reaches zero.

`Rc::downgrade` increments weak and returns `Weak`. `Weak::upgrade` reads counts through `WeakInner`; if strong is zero or the pointer is the sentinel, it returns `None`, otherwise it increments strong and constructs an `Rc`.

`new_cyclic_in` allocates an uninitialized `RcInner` with strong 0 and weak 1, passes a `Weak` to the closure, writes the returned value, then sets strong to 1. Upgrading during the closure fails because strong is still zero.

Raw pointer reconstruction computes the offset from the payload pointer back to `RcInner` with `data_offset`, which is based on `RcInner<()>` layout and the payload alignment. This supports unsized payloads while avoiding references to possibly misaligned `RcInner<T>`.

`make_mut` implements clone-on-write. If strong count is greater than one, it clones into a new allocation. If only weak references remain, it moves bytes into a new allocation and disassociates existing weak pointers. If the allocation is already unique, it returns a mutable reference directly.

Slice and unsized constructors allocate an `RcInner` layout that extends the header layout by the value layout, initialize counts, and then write or copy element bytes into the value area. Guards clean up partially initialized slices if iteration panics.

## Dependencies

- Core dependencies include `Any`, `Cell`, `CloneFromCell`, `CloneToUninit`, `UseCloned`, comparison/hash traits, `abort`, unsizing/coercion traits, `ManuallyDrop`, `Alignment`, `NonZeroUsize`, `Deref`, `DerefMut`, `Pin`, `ptr`, `NonNull`, `drop_in_place`, `fmt`, and `hint`.
- Alloc dependencies include `handle_alloc_error`, `AllocError`, `Allocator`, `Global`, `Layout`, `Cow`, `ToOwned`, `Box`, `String`, and `Vec`.
- Depends on `Box` for initial sized allocation and on raw allocator APIs for unsized/slice allocation.
- Uses specialization-style traits for optimized slice construction from trivially cloneable data and trusted-length iterators.

## Integration Points

- Exposed as `alloc::rc` by `lib.rs` when `not(no_rc)` and normally re-exported as `std::rc`.
- Integrates with `Box`, `Vec`, `String`, `Cow`, slices, arrays, trait objects, `Any`, `Pin`, and allocator API.
- `Rc` implements `Deref`, `Borrow`, `AsRef`, comparison, hashing, display/debug/pointer formatting, `From`, `TryFrom`, and `FromIterator` where appropriate.
- `Rc<T, A>` has an unstable `Allocator` impl when `T: Allocator`, forwarding allocation operations to the inner allocator value.
- Raw APIs are FFI and manual lifetime integration points; they require exact pairing of `into_raw`/`from_raw` and allocator compatibility.

## Risks

- Reference-count overflow is handled by abort after wrapping to zero. Forgetting many `Rc`/`Weak` values can trigger this degenerate path; silently continuing would be unsound.
- Raw pointer APIs are unsafe because double reconstruction, wrong allocator, wrong type layout, or stale pointers can cause double free, leaks, or undefined behavior.
- Unsized layout math is delicate. `rc_inner_layout_for_value_layout`, `data_offset`, and metadata-preserving casts must remain consistent for slices, trait objects, and extern types.
- `get_mut_unchecked` is unsafe even with `&mut Rc` if other aliases of different types or lifetimes exist.
- `make_mut` copies bytes for unsized values when only weak references exist; its correctness depends on uniqueness of strong ownership and proper weak disassociation.
- `new_cyclic_in` must retain the temporary weak owner while running the closure so allocation remains valid if the closure panics.
- The non-atomic counts are a design constraint. Accidentally making the type transferable across threads would invalidate its synchronization assumptions.
- `Weak::new` uses a sentinel pointer. All code that touches a weak pointer must handle the dangling sentinel before dereferencing.

## Test/Build Signals

- This file contains extensive doctests in public API documentation, covering construction, cyclic initialization, uninitialized/zeroed initialization, raw pointer round trips, counts, mutation, downcasting, conversions, iteration collection, weak upgrade, and `UniqueRc`.
- There are no local `#[test]` unit tests in this file; validation mainly comes from doctests plus the broader Rust library test suite for `alloc` and `std::rc`.
- Build signals include cfg coverage for `no_global_oom_handling`, allocator API feature gates, unsized coercions, pin coercions, and unstable `unique_rc_arc`/`smart_pointer_try_map` paths.
- Miri-style testing is important for this file because its core risks are pointer provenance, aliasing, initialization, and deallocation order.
