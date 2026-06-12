# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/allow_attributes.rs

## Purpose
This helper implements the check behind `ALLOW_ATTRIBUTES`, encouraging `#[expect]` instead of outer `#[allow]` attributes.

## Important APIs/Data Structures
The only public helper is `check(cx, attr)`. It uses the lint constant from the parent `attrs` module and inspects `rustc_ast::Attribute`.

## Control Flow
`check` skips external macro and proc-macro attributes, requires an outer attribute, extracts the path span, and emits a machine-applicable suggestion replacing `allow` with `expect`.

## Dependencies
It depends on parent lint constants, Clippy diagnostics and proc-macro filtering, rustc AST attribute extension APIs, early lint context, and `Applicability`.

## Integration Points
`attrs/mod.rs` calls this from `PostExpansionEarlyAttributes::check_attribute` for `allow` attributes when lint reasons are supported by MSRV.

## Risks
The replacement assumes a simple path-span edit from `allow` to `expect`. It intentionally ignores inner attributes and macro-generated code.

## Test/Build Signals
Tests should cover outer `allow`, inner `allow`, proc-macro/generated attributes, and MSRV gating through the parent pass.
