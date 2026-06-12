# Research: sources/rust/src/tools/clippy/clippy_lints/src/pub_underscore_fields.rs

## Purpose

Warns when a public struct field starts with an underscore, because underscore naming conventionally communicates intentional unused/private detail.

## Important APIs/Data Structures

`PubUnderscoreFields` stores `PubUnderscoreFieldsBehaviour` from configuration. `check_item` inspects struct fields and delegates emission decisions based on behavior and field/type visibility details.

## Control Flow

The pass filters to structs, iterates public fields whose identifiers start with `_`, applies behavior-specific exemptions such as doc-hidden or serialization-related cases, and emits PUB_UNDERSCORE_FIELDS with guidance to remove `pub` or rename the field.

## Dependencies

Depends on Clippy config, HIR struct/field data, doc-hidden attribute checks, result/path helpers, lang items, and diagnostics.

## Integration Points

Standalone late pass. It integrates with project configuration to decide when public underscore fields are considered acceptable.

## Risks

Configuration semantics and exemptions are important to avoid warning on intentional public API compatibility fields. Generated or doc-hidden APIs may be treated differently.

## Test/Build Signals

Signals include UI tests for public underscore fields, private fields, config behavior variants, doc-hidden cases, serialization-like exemptions, and tuple/unit structs.
