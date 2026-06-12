# Research: sources/rust/src/tools/clippy/tests/ui/ptr_eq.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_eq`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 24 expects `ptr_eq` near `let _ = a as *const _ as usize == b as *const _ as usize;`; line 26 expects `ptr_eq` near `let _ = a as *const _ == b as *const _;`; line 52 expects `ptr_eq` near `let _ = x as *const u32 == y as *mut u32 as *const u32;`; line 55 expects `ptr_eq` near `let _ = x as *const u32 != y as *mut u32 as *const u32;`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_eq`.
- Defined functions, types, constants, or macros include `main`, `mac`, `another_mac`.
- Important APIs and operations exercised include `main`, `a.as_ptr`, `b.as_ptr`, `mac!`, `another_mac!`, `a.as_mut_ptr`, `b.as_mut_ptr`, `core::ptr::eq`, `const`.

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
- Expected behavior is tied to ``ptr_eq``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 6 `//~` expectation marker(s) for `ptr_eq`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

