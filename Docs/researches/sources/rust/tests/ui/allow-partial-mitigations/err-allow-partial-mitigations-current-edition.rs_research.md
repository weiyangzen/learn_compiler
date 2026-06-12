# Research: sources/rust/tests/ui/allow-partial-mitigations/err-allow-partial-mitigations-current-edition.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `err-allow-partial-mitigations-current-edition.rs`. Its local comment context identifies the scenario as: "msvc has an extra unwind dependency of std, normalize it in the error messages".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: control-flow-2024-explicit-deny`
- `ignore-nvptx64 stack protector is not supported`
- `ignore-wasm32-unknown-unknown stack protector is not supported`
- `edition: 2024`
- `normalize-stderr: "\b(unwind|libc)\b" -> "unwind/libc"`
- `[control-flow-2024-explicit-deny] compile-flags: -C control-flow-guard=on -Z deny-partial-mitigations=control-flow-guard`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: revisions: control-flow-2024-explicit-deny; ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown stack protector is not supported; edition: 2024; normalize-stderr: "\b(unwind|libc)\b" -> "unwind/libc"; [control-flow-2024-explicit-deny] compile-flags: -C control-flow-guard=on -Z deny-partial-mitigations=control-flow-guard. Inline diagnostic markers: ERROR=5. The expected build signal is matching compiler diagnostics.
