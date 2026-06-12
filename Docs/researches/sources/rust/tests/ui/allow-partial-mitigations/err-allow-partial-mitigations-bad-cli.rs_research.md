# Research: sources/rust/tests/ui/allow-partial-mitigations/err-allow-partial-mitigations-bad-cli.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `err-allow-partial-mitigations-bad-cli.rs`. Its local comment context identifies the scenario as: "test that the list of mitigations in the error message is generated correctly".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `ignore-nvptx64 stack protector is not supported`
- `ignore-wasm32-unknown-unknown stack protector is not supported`
- `edition:future`
- `compile-flags: -Z unstable-options -Z deny-partial-mitigations=garbage`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown stack protector is not supported; edition:future; compile-flags: -Z unstable-options -Z deny-partial-mitigations=garbage. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.
