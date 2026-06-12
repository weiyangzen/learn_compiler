# Research: sources/rust-clippy/clippy_lints/src/swap_ptr_to_ref.rs

## Purpose
Implements the `SWAP_PTR_TO_REF` suspicious lint. It warns on `core::mem::swap` calls where either argument is a mutable reference created by dereferencing a raw pointer, recommending `core::ptr::swap`.

## Important APIs/Data Structures
`SwapPtrToRef` is a late lint. `is_ptr_to_ref` returns whether an argument has the shape `&mut *ptr` and, when possible, the span of the raw pointer expression for suggestions.

## Control Flow
`check_expr` matches two-argument calls to diagnostic item `mem_swap`. It analyzes both arguments with `is_ptr_to_ref`; if either comes from a raw pointer, it emits the lint. If suitable pointer spans are available for all pointer-derived arguments, it suggests `core::ptr::swap(ptr1, ptr2)`.

## Dependencies
The lint depends on HIR call/borrow/unary expression matching, type checking for raw pointers, syntax contexts, snippet extraction, and diagnostic item resolution.

## Integration Points
It bridges `mem` and `ptr` APIs by recognizing a safety issue specific to references derived from raw pointers, where overlap may make `mem::swap` undefined behavior.

## Risks
The shape matcher only detects direct `&mut *ptr` forms. Suggestions are omitted when spans are unsuitable, because blindly replacing a reference expression can be wrong.

## Test/Build Signals
No inline tests are present. UI tests should cover one or both pointer-derived arguments, non-pointer mutable references, span-context mismatch, imported `swap`, and generated-code exclusions.
