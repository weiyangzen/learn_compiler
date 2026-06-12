# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/heap.h

## Purpose

`heap.h` declares the Cygwin user heap initialization entry point and a helper macro for testing whether a pointer lies inside the process user heap tracked by `cygheap`.

The header is small but important because heap membership is used by runtime code that must distinguish Cygwin-managed heap memory from other addresses.

## Important APIs and Data Structures

`heap_init()` is the only function declaration. It initializes heap management for the process.

`inheap(s)` is a macro that returns true when all of the following are true:

- `cygheap->user_heap.ptr` is set.
- `s` is non-null.
- `s` is greater than or equal to `cygheap->user_heap.base`.
- `s` is less than or equal to `cygheap->user_heap.top`.

The macro casts the tested pointer and heap bounds to `char *` for address comparisons.

The header includes `perprocess.h`, which supplies the visible declaration of `cygheap` and its `user_heap` fields.

## Control Flow

Runtime startup calls `heap_init()` before code relies on Cygwin heap state. After initialization, callers use `inheap(s)` as a quick membership test before making decisions that depend on whether an address belongs to the managed user heap.

The macro is defensive against uninitialized heap state and null inputs: if the heap pointer is not established or the tested pointer is null, the result is false.

## Dependencies

`heap.h` depends directly on `perprocess.h`. It assumes `cygheap` is available and that `cygheap->user_heap` has at least `ptr`, `base`, and `top` members.

The macro depends on C/C++ pointer comparison after casting to `char *`. It does not include standard headers itself.

## Integration Points

`heap_init()` integrates with process initialization. `inheap(s)` integrates with any runtime component that needs to validate heap ownership, avoid freeing or relocating non-heap memory, or handle heap-specific behavior.

Because it reads global `cygheap` state directly, this header is coupled to Cygwin's per-process data model rather than an isolated allocator object.

## Risks

`inheap(s)` is a macro, so its argument may be evaluated more than once only through the textual expression `s`; callers should avoid arguments with side effects. It also performs a range check only; it does not prove that `s` points to a live allocation.

The upper-bound comparison is inclusive (`<= top`). Correctness depends on the meaning of `user_heap.top`; if `top` is an exclusive end pointer elsewhere, the macro could classify one past the heap as inside.

Using `inheap()` before `heap_init()` should return false because of the `user_heap.ptr` guard, but callers that require initialized heap state still need explicit initialization ordering.

Concurrent heap growth or shrinkage could make a raw range check stale if callers use it without appropriate synchronization.

## Test and Build Signals

Build signals include successful compilation of runtime files that include `heap.h` and expect `cygheap` from `perprocess.h`.

Runtime signals include `heap_init()` establishing non-null heap tracking, `inheap(NULL)` returning false, stack/static/foreign pointers returning false, allocated user-heap pointers returning true, and boundary tests at `base` and `top` matching the intended inclusive/exclusive heap-bound contract.
