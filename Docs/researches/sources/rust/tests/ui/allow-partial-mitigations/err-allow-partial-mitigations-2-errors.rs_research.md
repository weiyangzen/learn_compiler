# Research: sources/rust/tests/ui/allow-partial-mitigations/err-allow-partial-mitigations-2-errors.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `err-allow-partial-mitigations-2-errors.rs`. Its local comment context identifies the scenario as: "msvc has an extra unwind dependency of std, normalize it in the error messages".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: both enable-separately-disable-together enable-together-disable-separately`
- `ignore-nvptx64 stack protector is not supported`
- `ignore-wasm32-unknown-unknown stack protector is not supported`
- `edition:future`
- `normalize-stderr: "\b(unwind|libc)\b" -> "unwind/libc"`
- `[both] compile-flags: -Z unstable-options -C control-flow-guard=on -Z stack-protector=all`
- `[enable-separately-disable-together] compile-flags: -Z unstable-options  -C control-flow-guard=on -Z stack-protector=all -Z allow-partial-mitigations=stack-protector -Z allow-partial-mitigations=control-flow-guard -Z deny-partial-mitigations=control-flow-guard,stack-protector`
- `[enable-together-disable-separately] compile-flags: -Z unstable-options  -C control-flow-guard=on -Z stack-protector=all -Z allow-partial-mitigations=stack-protector,control-flow-guard -Z deny-partial-mitigations=control-flow-guard -Z deny-partial-mitigations=stack-protector`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: revisions: both enable-separately-disable-together enable-together-disable-separately; ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown stack protector is not supported; edition:future; normalize-stderr: "\b(unwind|libc)\b" -> "unwind/libc"; [both] compile-flags: -Z unstable-options -C control-flow-guard=on -Z stack-protector=all; [enable-separately-disable-together] compile-flags: -Z unstable-options  -C control-flow-guard=on -Z stack-protector=all -Z allow-partial-mitigations=stack-protector -Z allow-partial-mitigations=control-flow-guard -Z deny-partial-mitigations=control-flow-guard,stack-protector; [enable-together-disable-separately] compile-flags: -Z unstable-options  -C control-flow-guard=on -Z stack-protector=all -Z allow-partial-mitigations=stack-protector,control-flow-guard -Z deny-partial-mitigations=control-flow-guard -Z deny-partial-mitigations=stack-protector. Inline diagnostic markers: ERROR=10. The expected build signal is matching compiler diagnostics.
