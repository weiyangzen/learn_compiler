# Research: sources/rust-clippy/tests/ui/unnecessary_unsafety_doc.rs

## Purpose

This UI test exercises `clippy::unnecessary_unsafety_doc` where `# Safety` sections appear on safe items or in contexts that do not require unsafe documentation.

## Important APIs/Data Structures

Primary lint surface: `clippy::let_unit_value`, `clippy::needless_pass_by_ref_mut`, `clippy::unnecessary_safety_doc`. Functions: `destroy_the_planet`, `apocalypse`, `you_dont_see_me`, `only_crate_wide_accessible`, `republished`, `woefully_underdocumented`, `documented`, `method`, and 14 more. Structs: `Struct`, `T`. Traits: `SafeTraitSafeMethods`, `SafeTrait`, `DocumentedSafeTrait`, `DocumentedSafeTraitWithImplementationHeader`. Macros: `very_safe`. Modules: `private_mod`, `__macro`. Imports and extern crates include `proc_macros`, `proc_macros::external`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `private_mod`, `__macro` isolate issue regressions and non-lint cases; macros `very_safe` create expansion-boundary cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 7 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`. Code dependencies are local/std paths or listed extern crates: `proc_macros`, `proc_macros::external`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_unsafety_doc.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; unsafe code and raw pointers make automatic suggestions higher risk; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; 7 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_safety_doc` (7). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
