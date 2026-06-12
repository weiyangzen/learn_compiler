# Research: sources/llvm-project/openmp/runtime/src/kmp_utils.h

## Purpose

`kmp_utils.h` provides a small internal utility template, `SimpleVLA`, used as a C++ replacement for variable-length arrays. It gives callers a stack-backed buffer for small fixed thresholds and automatically falls back to runtime heap allocation when the requested element count exceeds that threshold.

## Important APIs/Data Structures

- `template <typename T, unsigned N = 8> class SimpleVLA final` is the only definition in this header.
- `StackBuffer[N]` is the inline fixed-size storage used when the requested element count is at most `N`.
- `HeapBuffer` stores the heap allocation returned by `__kmp_allocate` when the requested element count is greater than `N`.
- `Ptr` points at either `StackBuffer` or `HeapBuffer`.
- `explicit SimpleVLA(unsigned NumOfElements) noexcept` selects stack or heap backing.
- `~SimpleVLA()` frees `HeapBuffer` with `__kmp_free` when heap storage was used.
- `operator T *()` and `operator const T *() const` let a `SimpleVLA` instance be passed to APIs expecting a raw contiguous array pointer.

## Control Flow

Construction requires an element count. The default constructor and copy/move operations are deleted, which keeps ownership single and avoids accidental double-free of heap storage. If `NumOfElements <= N`, `Ptr` remains pointed at `StackBuffer` and no runtime allocation occurs. If `NumOfElements > N`, the constructor allocates `NumOfElements * sizeof(T)` bytes with `__kmp_allocate`, casts the result to `T *`, stores it in `HeapBuffer`, and updates `Ptr`.

Destruction checks whether `HeapBuffer` is non-null. Stack-backed instances do nothing; heap-backed instances release the allocation through `__kmp_free`. Pointer conversion operators expose the selected storage without bounds tracking.

## Dependencies

- Includes `<cstddef>` for size-related declarations.
- Includes `kmp.h` for `__kmp_allocate` and `__kmp_free`.
- Relies on `__kmp_allocate` returning storage suitably aligned for objects used with this helper.
- Relies on callers to initialize elements as needed; the class only reserves raw storage and does not run constructors for heap elements beyond whatever semantics `__kmp_allocate` provides.

## Integration Points

This header is intended for runtime code that previously used compiler-specific or C99-style VLAs and wants a small automatic buffer without warning-prone VLA syntax. Callers can declare `SimpleVLA<T, N> tmp(count);` and pass `tmp` to existing C-style routines through the implicit pointer conversion.

The helper integrates with libomp memory accounting and diagnostics by using the runtime allocation wrappers instead of direct `malloc` and `free`.

## Risks

`SimpleVLA` does not store the requested element count and does not perform bounds checks. Callers must ensure all indexing stays below the count passed to the constructor.

The heap-size calculation `NumOfElements * sizeof(T)` is not overflow-checked in this header. Extremely large counts could wrap before allocation.

The implementation allocates raw bytes and frees raw bytes. It is safest for trivial or POD-like element types; using it with non-trivial C++ objects would not call constructors or destructors for individual elements.

The implicit conversion to raw pointer is convenient but can hide lifetime errors if the pointer escapes the `SimpleVLA` object's scope.

Because the stack buffer always contains `N` elements, large `T` or large `N` values can increase stack usage even when the requested count is small.

## Test/Build Signals

Compile tests should instantiate `SimpleVLA` with default and custom `N`, verify copy and move operations are rejected, and confirm it converts to mutable and const pointers.

Runtime tests should cover stack-backed counts `0`, `1`, and `N`, plus heap-backed count `N + 1`, with writes and reads through the converted pointer. Sanitizer builds are useful for catching bounds and lifetime misuse in callers.

Build signals include successful inclusion from C++ runtime files and no dependency cycles through `kmp.h`. Allocation-failure behavior follows `__kmp_allocate`, so tests should not expect local null handling in this class.
