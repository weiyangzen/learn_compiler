# Research: sources/rust/src/tools/clippy/tests/ui/ptr_offset_by_literal.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_offset_by_literal`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 13 expects `ptr_offset_by_literal` near `let _ = ptr.offset(0);`; line 15 expects `ptr_offset_by_literal` near `let _ = ptr.offset(-0);`; line 18 expects `ptr_offset_by_literal` near `let _ = ptr.offset(5);`; line 20 expects `ptr_offset_by_literal` near `let _ = ptr.offset(-5);`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_offset_by_literal`.
- Suppressed helper lints: `inconsistent_digit_grouping`, `byte_char_slices`.
- Defined functions, types, constants, or macros include `main`, `offs`, `CONST`.
- Important APIs and operations exercised include `main`, `arr.as_ptr`, `ptr.offset`, `ptr.wrapping_offset`, `e.offset`, `offs!`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.
- Expected behavior is tied to ``ptr_offset_by_literal``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 12 `//~` expectation marker(s) for `ptr_offset_by_literal`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

