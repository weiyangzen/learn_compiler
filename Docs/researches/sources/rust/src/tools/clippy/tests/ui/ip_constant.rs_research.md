# Research: sources/rust/src/tools/clippy/tests/ui/ip_constant.rs

## Purpose
This Clippy UI test fixture exercises literal IP address constants that should use IP address types. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: no lint; no lint; no lint.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::ip_constant`, `clippy::identity_op`, `clippy::eq_op`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Imports/modules used by the fixture: `use std::net::Ipv4Addr;`, `use std::net::Ipv6Addr;`, `use std::net;`.
- Callable entry points and helpers include `literal_test1`, `literal_test2`, `literal_test3`, `wrapped_in_parens`, `const_test1`, `const_test2`, `macro_test`, `main`.
- Notable macro calls include `ipv4_new`, `macro_rules`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::net::Ipv4Addr`, `std::net::Ipv6Addr`, `std::net`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (21 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 132 lines, 114 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::ip_constant`, `clippy::identity_op`, `clippy::eq_op`.
- Inline annotations provide 21 local diagnostic expectations for stderr comparison.
