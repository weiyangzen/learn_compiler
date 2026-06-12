# Research: sources/rust/tests/ui/allow-partial-mitigations/ok-allow-partial-mitigations-minicore.rs

## Purpose
This UI test fixture exercises `-Z allow-partial-mitigations` / `-Z deny-partial-mitigations` compiler flag behavior in `ok-allow-partial-mitigations-minicore.rs`. Its local comment context identifies the scenario as: "^ enables stack-protector for both minicore and this crate".

## Important APIs/Data Structures
Declared items include `foo`.

## Control Flow
The fixture defines helper functions (`foo`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:future`
- `revisions: default deny`
- `[default] compile-flags: -Z unstable-options -Z stack-protector=all`
- `[deny] compile-flags: -Z deny-partial-mitigations=stack-protector -Z unstable-options -Z stack-protector=all`
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_std]`
- `#![no_core]`
- `extern crate minicore`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: check-pass; edition:future; revisions: default deny; [default] compile-flags: -Z unstable-options -Z stack-protector=all; [deny] compile-flags: -Z deny-partial-mitigations=stack-protector -Z unstable-options -Z stack-protector=all. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
