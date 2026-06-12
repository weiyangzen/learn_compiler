# Research: sources/rust/tests/ui/structs-enums/issue-2718-a.rs

## Purpose

`sources/rust/tests/ui/structs-enums/issue-2718-a.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a compile-fail diagnostic test, key declarations include struct SendPacket, fn main and keeps the compiler behavior around `issue-2718-a.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `SendPacket`, `Pong`
- Type declarations: `Ping`
- Fn declarations: `main`
- Imported or linked items: `mod pingpong {`, `use crate::SendPacket`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `mod pingpong {`, `use crate::SendPacket`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR recursive type 'Pong' has infinite size`.
