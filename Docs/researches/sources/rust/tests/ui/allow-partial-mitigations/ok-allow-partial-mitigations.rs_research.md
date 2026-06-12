# Research: sources/rust/tests/ui/allow-partial-mitigations/ok-allow-partial-mitigations.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `ok-allow-partial-mitigations.rs`. Its local comment context identifies the scenario as: "requesting both stack-protector and control-flow-guard and then allow-partial-mitigations it".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: stack-protector-explicit-allow stack-protector-and-control-flow-guard-explicit-allow stack-protector-deny-then-allow`
- `edition:future`
- `ignore-nvptx64 stack protector is not supported`
- `ignore-wasm32-unknown-unknown stack protector is not supported`
- `[stack-protector-and-control-flow-guard-explicit-allow] compile-flags: -Z unstable-options -Z stack-protector=all -C control-flow-guard=on -Z allow-partial-mitigations=stack-protector,control-flow-guard`
- `[stack-protector-explicit-allow] compile-flags:  -Z unstable-options -Z stack-protector=all -Z allow-partial-mitigations=stack-protector`
- `[stack-protector-deny-then-allow] compile-flags: -Z unstable-options -Z stack-protector=all -Z deny-partial-mitigations=stack-protector -Z allow-partial-mitigations=stack-protector`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: revisions: stack-protector-explicit-allow stack-protector-and-control-flow-guard-explicit-allow stack-protector-deny-then-allow; check-pass; edition:future; ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown stack protector is not supported; [stack-protector-and-control-flow-guard-explicit-allow] compile-flags: -Z unstable-options -Z stack-protector=all -C control-flow-guard=on -Z allow-partial-mitigations=stack-protector,control-flow-guard; [stack-protector-explicit-allow] compile-flags:  -Z unstable-options -Z stack-protector=all -Z allow-partial-mitigations=stack-protector; [stack-protector-deny-then-allow] compile-flags: -Z unstable-options -Z stack-protector=all -Z deny-partial-mitigations=stack-protector -Z allow-partial-mitigations=stack-protector. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
