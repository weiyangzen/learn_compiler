# Research: sources/rust/tests/ui/attributes/malformed-attrs.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/malformed-attrs.rs`. It enables `rustc_attrs, allow_internal_unstable, fn_align, optimize_attribute`.

## Important APIs/Data Structures
Named items and implementation surfaces: `test`, `test2`, `test3`, `baz`, `bar`, `thing`, `main`, `Test`, `Empty`, `Slenum`, `Hey`, `EmptyTrait`; plus 6 more.
Attributes and feature gates: `deny`, `feature`, `allow`, `windows_subsystem`, `unsafe`, `rustc_allow_const_fn_unstable`, `allow_internal_unstable`, `rustc_confusables`, `deprecated`, `doc`, `rustc_macro_transparency`, `repr`; plus 47 more.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `macros or macro expansion`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR malformed`, `^ ERROR `rustc_allow_const_fn_unstable` expects a list of feature names`, `| ERROR attribute should be applied to `const fn``, `^ ERROR `allow_internal_unstable` expects a list of feature names`, `| ERROR attribute cannot be used on`, `^ ERROR`, `| ERROR is not supported on functions`, `^ ERROR valid forms for the attribute are`, `| WARN this was previously accepted by the compiler`, `| WARN crate-level attribute should be an inner attribute`; plus 17 more.

## Dependencies
Imports and external crates: `wloop`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 229 source lines; 0 `async` tokens; 0 `.await` tokens; 85 attribute lines; 88 inline diagnostic markers.
