# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/sentry-defined-multiple-times.rs

## Purpose

Repeated sentry type generation: multiple template and non-template wrappers verify that generated sentry helper structs do not collide. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Wrapper`, `Wrapper_sentry`, `sentry`, `NotTemplateWrapper`, `NotTemplateWrapper_sentry`, `InlineNotTemplateWrapper`, `InlineNotTemplateWrapper_sentry`, `InlineTemplateWrapper`, and 9 more; modules: `root`, `whatever`; representation attributes: `repr(C)`.

## Control Flow

Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI.

## Dependencies

`std::os::raw` C integer and character aliases; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Integrates with bindgen namespace flattening/module generation; downstream references must use the generated module paths exactly. Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

The main risk is drift between this expected Rust and bindgen output after parser, naming, layout, or codegen changes.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
