# Research: sources/rust/library/proc_macro/src/bridge/arena.rs

## Purpose
Implements a minimal byte-slice arena allocator for the proc_macro bridge symbol interner without depending on rustc_arena.

## Important APIs/Data Structures
Defines constants `PAGE` and `HUGE_PAGE` and struct `Arena` with `start`, `end`, and `chunks`. Public crate API is `Arena::new` and `alloc_str`; internals include `grow`, `alloc_raw_without_grow`, and `alloc_raw`.

## Control Flow
Allocations consume bytes from the end of the current chunk. If insufficient space remains, `grow` allocates a new boxed uninitialized slice, doubling chunk size up to huge-page scale and ensuring the requested allocation fits. `alloc_str` copies UTF-8 bytes into arena storage and returns a mutable string slice.

## Dependencies
Depends on `Cell`, `RefCell`, `MaybeUninit`, boxed uninitialized slices, raw pointer address manipulation, and UTF-8 unchecked conversion after copying from a valid `&str`.

## Integration Points
Used by `bridge/symbol.rs` to store interned symbol strings for the client-side symbol interner.

## Risks
Unsafe pointer arithmetic and unchecked UTF-8 conversion must stay paired with valid source strings and chunk lifetime ownership. The arena only supports byte slices; expanding it to typed allocations would require new alignment and drop handling rules.

## Test/Build Signals
No local tests are present. Correctness is exercised indirectly by proc_macro symbol creation, identifier formatting, and bridge encode/decode paths during compiler/proc-macro tests.
