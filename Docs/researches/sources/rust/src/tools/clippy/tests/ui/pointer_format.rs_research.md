# Research: sources/rust/src/tools/clippy/tests/ui/pointer_format.rs
## Purpose
- This source is a focused Clippy UI coverage for `pointer_format`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 43 expects `pointer_format` near `let o = &format!("{m:p}");`; line 45 expects `pointer_format` near `let _ = format!("{m:?}");`; line 47 expects `pointer_format` near `println!("{g:p}");`; line 49 expects `pointer_format` near `panic!("{o:p}");`.

## Important APIs/Data Structures
- Primary lint surface: `pointer_format`.
- Imports and external crates: `use core::fmt::Debug`, `use core::marker::PhantomData`.
- Defined functions, types, constants, or macros include `fmt`, `unbounded`, `main`, `ContainsPointerDeep`, `ManualDebug`, `WithPointer`, `S`, `Foo`.
- Important APIs and operations exercised include `fmt`, `f.write_str`, `format!`, `main`, `println!`, `panic!`, `print!`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use core::fmt::Debug`, `use core::marker::PhantomData`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use core::fmt::Debug`, `use core::marker::PhantomData`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``pointer_format``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 7 `//~` expectation marker(s) for `pointer_format`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

