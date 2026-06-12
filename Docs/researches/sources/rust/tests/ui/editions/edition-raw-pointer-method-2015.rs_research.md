# Research: sources/rust/tests/ui/editions/edition-raw-pointer-method-2015.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-raw-pointer-method-2015.rs` (edition raw pointer method 2015). It carries expected diagnostics such as `^ error: type annotations needed [tyvar_behind_raw_pointer]`, `^^ warning: this is accepted in the current edition`.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Expected diagnostics: `^ error: type annotations needed [tyvar_behind_raw_pointer]`, `^^ warning: this is accepted in the current edition`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2015`.
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 12 line(s), so review should focus on the local regression rather than broad project behavior.
