# Research: sources/rust/tests/ui/lint/unreachable_pub.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `unreachable pub`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `count_neutrons`, `count_electrons`, `clone`, `beryllium`, `catalyze`, `foo`, `set_precision`, `set_micro_precision`, `get_neon`, `main`; structs `definition`, `Hydrogen`, `Calcium`, `Foo`, `Bar`, `Neon`, `Sodium`, `Magnesium`, `Aluminum`; enums `Helium`, `Weird`; traits `Boron`; macros `define_empty_struct_with_visibility`; consts `CARBON`; statics `NITROGEN`; modules `private_mod`, `private_in_private`, `crate_in_private`, `pub_in_private`, `tmp`, `fpu_precision`, `public_mod`; 2 impl block(s); lint attributes `allow(unused)`, `warn(unreachable_pub)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches, `unsafe` blocks or items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass; edition: 2018; run-rustfix. inline diagnostics: WARN=24. edition-sensitive: edition: 2018.

## Source-Derived Notes
- Notable comments: non-leaked `pub` items in private module should be linted | we lint on struct definition | but not on fields, even if they are `pub` as putting `pub(crate)`.
- Lint/topic tokens seen in source: `unreachable_pub`, `unused`.
- Macro calls present: `macro_rules`, `define_empty_struct_with_visibility`.
