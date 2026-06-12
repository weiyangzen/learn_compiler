# Research: sources/rust/src/tools/clippy/tests/ui/ptr_eq_no_std.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_eq`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 32 expects `ptr_eq` near `let _ = a as *const _ as usize == b as *const _ as usize;`; line 34 expects `ptr_eq` near `let _ = a as *const _ == b as *const _;`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_eq`.
- Imports and external crates: `use core::panic::PanicInfo`.
- Defined functions, types, constants, or macros include `eh_personality`, `panic`, `main`, `mac`, `another_mac`.
- Important APIs and operations exercised include `eh_personality`, `panic`, `main`, `a.as_ptr`, `b.as_ptr`, `mac!`, `another_mac!`, `a.as_mut_ptr`, `b.as_mut_ptr`, `core::ptr::eq`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use core::panic::PanicInfo`.
- Uses a no-std environment and therefore depends on `core`/`alloc` where explicitly imported.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use core::panic::PanicInfo`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- No-std fixtures must avoid accidentally adding standard-library dependencies or panic/runtime assumptions.
- Expected behavior is tied to ``ptr_eq``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 2 `//~` expectation marker(s) for `ptr_eq`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

