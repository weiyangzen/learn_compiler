# Research: sources/rust/tests/ui/allow-partial-mitigations/ok-allow-partial-mitigations-current-edition.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `ok-allow-partial-mitigations-current-edition.rs`. Its local comment context identifies the scenario as: "check that the `-C control-flow-guard=on` overrides the `-Z deny-partial-mitigations=control-flow-guard`,".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where match expressions drive pattern/type behavior.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: control-flow-guard-2024-default control-flow-guard-2024-deny-reset-by-mitigation stack-protector-2024-deny-reset-by-mitigation stack-protector-2024-allow-deny-reset-by-mitigation`
- `ignore-nvptx64 stack protector is not supported`
- `ignore-wasm32-unknown-unknown stack protector is not supported`
- `edition: 2024`
- `[control-flow-guard-2024-default] compile-flags: -C control-flow-guard=on`
- `[control-flow-guard-2024-deny-reset-by-mitigation] compile-flags: -Z deny-partial-mitigations=control-flow-guard -C control-flow-guard=on`
- `[stack-protector-2024-deny-reset-by-mitigation] compile-flags: -Z deny-partial-mitigations=stack-protector -Z stack-protector=all`
- `[stack-protector-2024-allow-deny-reset-by-mitigation] compile-flags: -Z unstable-options -Z allow-partial-mitigations=stack-protector -Z deny-partial-mitigations=stack-protector -Z stack-protector=all`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: revisions: control-flow-guard-2024-default control-flow-guard-2024-deny-reset-by-mitigation stack-protector-2024-deny-reset-by-mitigation stack-protector-2024-allow-deny-reset-by-mitigation; check-pass; ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown stack protector is not supported; edition: 2024; [control-flow-guard-2024-default] compile-flags: -C control-flow-guard=on; [control-flow-guard-2024-deny-reset-by-mitigation] compile-flags: -Z deny-partial-mitigations=control-flow-guard -C control-flow-guard=on; [stack-protector-2024-deny-reset-by-mitigation] compile-flags: -Z deny-partial-mitigations=stack-protector -Z stack-protector=all; [stack-protector-2024-allow-deny-reset-by-mitigation] compile-flags: -Z unstable-options -Z allow-partial-mitigations=stack-protector -Z deny-partial-mitigations=stack-protector -Z stack-protector=all. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
