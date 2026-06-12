# Research: sources/rust-clippy/tests/ui/ip_constant.rs

## Purpose
This UI test exercises `clippy::ip_constant`, `clippy::identity_op`, `clippy::eq_op` coverage for ip constant scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::ip_constant, clippy::identity_op, clippy::eq_op
- Functions: literal_test1, literal_test2, literal_test3, wrapped_in_parens, const_test1, const_test2, macro_test, main
- Macros: ipv4_new
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- Crate attributes: #![warn(clippy::ip_constant)]; #![allow(dead_code)]; #![allow(clippy::identity_op)]; #![allow(clippy::eq_op)]
- Imports: std::net::Ipv4Addr; std::net::Ipv6Addr; std::net

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::ip_constant, clippy::identity_op, clippy::eq_op, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 132 lines, 3425 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::ip_constant)]; #![allow(dead_code)]; #![allow(clippy::identity_op)]; #![allow(clippy::eq_op)].
- Inline comments mark expected behavior, including: no lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
