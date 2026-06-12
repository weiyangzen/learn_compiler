# Research: sources/rust/src/tools/clippy/clippy_lints/src/empty_enums.rs

## Purpose
This module implements `EMPTY_ENUMS`, a pedantic lint that suggests using the never type `!` or a wrapper around it instead of an enum with no variants.

## Important APIs/Data Structures
`EmptyEnums` is a `LateLintPass` that inspects `ItemKind::Enum` and variant lists.

## Control Flow
`check_item` emits only when an enum has zero variants, the `never_type` feature is enabled, and the enum span does not contain `cfg` attributes. The diagnostic includes help text rather than a direct rewrite.

## Dependencies
The lint depends on HIR item inspection, rustc feature flags, Clippy `span_contains_cfg`, and diagnostics.

## Integration Points
It is feature-gated by `never_type`, connecting the lint's suggestion to compiler support. It intentionally avoids cfg-containing spans because conditional variants can make an enum empty only in the current configuration.

## Risks
Empty enums can be used intentionally for distinct uninhabited types, FFI markers, or cfg-sensitive APIs. The lint does not provide a machine rewrite because replacement choice is design-dependent.

## Test/Build Signals
Tests should cover empty enums with `never_type` enabled, non-empty enums, cfg-gated variant lists, feature-disabled behavior, and public/private API contexts.
