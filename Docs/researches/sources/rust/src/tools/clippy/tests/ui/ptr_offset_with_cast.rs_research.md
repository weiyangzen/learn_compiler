# Research: sources/rust/src/tools/clippy/tests/ui/ptr_offset_with_cast.rs
## Purpose
- This source is a focused Clippy UI coverage touching `unnecessary_cast, useless_vec, needless_borrow` behavior. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 13 expects `ptr_offset_with_cast` near `let _ = ptr.offset(offset_usize as isize);`; line 18 expects `ptr_offset_with_cast` near `let _ = ptr.wrapping_offset(offset_usize as isize);`; line 26 expects `ptr_offset_with_cast` near `let _ = (&ptr).offset(offset_usize as isize);`; line 28 expects `ptr_offset_with_cast` near `let _ = (&ptr).wrapping_offset(offset_usize as isize);`.

## Important APIs/Data Structures
- Defined functions, types, constants, or macros include `main`, `offset`, `wrapping_offset`, `S`.
- Important APIs and operations exercised include `main`, `vec.as_ptr`, `ptr.offset`, `ptr.wrapping_offset`, `S.offset`, `S.wrapping_offset`, `offset`, `wrapping_offset`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture provides helper definitions consumed by a sibling UI test rather than acting as a standalone lint target.

## Risks
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.

## Test/Build Signals
- Contains 4 `//~` expectation marker(s) for `ptr_offset_with_cast`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

