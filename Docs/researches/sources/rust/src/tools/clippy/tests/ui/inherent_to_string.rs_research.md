# Research: sources/rust/src/tools/clippy/tests/ui/inherent_to_string.rs

## Purpose
This Clippy UI test fixture exercises inherent to_string methods that should usually be Display implementations. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should be detected; emit warning; Should not be detected as it does not match the function signature; Should not be detected as it is a free function.

## Important APIs/Data Structures
- Rust lint/feature attributes also shape compilation: `improper_ctypes_definitions`.
- Imports/modules used by the fixture: `use std::fmt;`.
- Local data types include `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`.
- Implementation blocks cover `A`, `B`, `C`, `fmt::Display for C`, `Display for C") } } impl FalsePositive for D`, `FalsePositive for D".to_string() } } impl E`, `F`, `G`, `H`, `I`.
- Callable entry points and helpers include `to_string`, `to_str`, `fmt`, `main`.
- Notable macro calls include `write`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::fmt`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.

## Test/Build Signals
- Source size: 132 lines, 105 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is successful compiletest execution with any expected diagnostics for this fixture.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
