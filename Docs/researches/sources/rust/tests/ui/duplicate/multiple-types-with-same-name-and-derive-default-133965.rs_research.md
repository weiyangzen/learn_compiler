# Research: sources/rust/tests/ui/duplicate/multiple-types-with-same-name-and-derive-default-133965.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `multiple-types-with-same-name-and-derive-default-133965.rs` (multiple types with same name and derive default 133965). It carries expected diagnostics such as `ERROR: struct takes 0 lifetime arguments but 1 lifetime argument was supplied`, `ERROR: struct takes 0 generic arguments but 1 generic argument was supplied`, `ERROR: lifetime parameter `'a` is never used`, plus 1 more.

## Important APIs/Data Structures
- Types/traits/unions: `NonGeneric`.
- Functions/methods: `main`.
- Attributes/directives in code: `derive`.
- Expected diagnostics: `ERROR: struct takes 0 lifetime arguments but 1 lifetime argument was supplied`, `ERROR: struct takes 0 generic arguments but 1 generic argument was supplied`, `ERROR: lifetime parameter `'a` is never used`, `ERROR: the name `NonGeneric` is defined multiple times`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 4 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `needs-rustc-debug-assertions`.
- Expected diagnostics are part of the pass condition: 4 marker(s) are present.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.
