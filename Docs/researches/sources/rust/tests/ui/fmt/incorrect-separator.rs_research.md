# Research: sources/rust/tests/ui/fmt/incorrect-separator.rs

## Purpose
This UI test targets Rust formatting machinery in `incorrect-separator`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::iter; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/incorrect-separator.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/incorrect-separator.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR expected `,`, found `.`; //~^ ERROR expected `,`, found `/`; //~^ ERROR expected `,`, found `;`; //~^ ERROR expected `,`, found `iter`; //~^^ ERROR unknown start of token: \u{326}; //~^^ ERROR fail
