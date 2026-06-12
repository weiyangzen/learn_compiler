# Research: sources/rust/src/tools/clippy/tests/ui/pattern_type_mismatch/pattern_structs.rs
## Purpose
- This source is a focused Clippy UI coverage for `pattern_type_mismatch`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 13 expects `pattern_type_mismatch` near `let Struct { .. } = ref_value;`; line 16 expects `pattern_type_mismatch` near `if let &Struct { ref_inner: Some(_) } = ref_value {}`; line 19 expects `pattern_type_mismatch` near `if let Struct { ref_inner: Some(_) } = *ref_value {}`; line 37 expects `pattern_type_mismatch` near `if let StructEnum::Var { .. } = ref_value {}`.

## Important APIs/Data Structures
- Primary lint surface: `pattern_type_mismatch`.
- Defined functions, types, constants, or macros include `main`, `struct_types`, `struct_enum_variants`, `Struct`, `StructEnum`.
- Important APIs and operations exercised include `main`, `struct_types`, `struct_enum_variants`.

## Control Flow
- Exercises reference-sensitive pattern matching through `match`, `if let`, `while let`, `for`, `let`, function parameters, closures, and macro-expanded patterns where present.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``pattern_type_mismatch``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 8 `//~` expectation marker(s) for `pattern_type_mismatch`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

