# Research: sources/rust/tests/ui/linkage-attr/linkage-attr-mutable-static.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. The file comment notes: ! The symbols are resolved by the linker. It doesn't make sense to change ! them at runtime, so deny mutable statics with #[linkage]. FIXME(static_mut_refs): Do not allow `static_mut_refs` lint

## Important APIs/Data Structures
Top-level declarations include fn `main`, static `mut`, static `mut`. Relevant crate/item attributes include `feature(linkage)`, `allow(static_mut_refs)`, `linkage = "extern_weak"`, `linkage = "weak"`.

Key declared items:
- `fn main`
- `static mut`
- `static mut`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `feature linkage`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
