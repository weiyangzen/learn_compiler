# Research: sources/rust/src/tools/miri/triagebot.toml

## Purpose
This configuration tells triagebot how to route labels, pings, and shortcuts for the Miri tool area.

## Important APIs/data structures
Important data is TOML tables for relabeling, assign/ping behavior, and project-specific triage metadata. Notable declarative keys/sections include `[relabel]`, `allow-unauthenticated`, `"A-*",`, `"C-*",`, `"E-*",`, `"I-*",`, `"S-*",`, `]`.

## Control flow
Control flow is declarative: the owning tool reads the configuration and applies the fields during test selection, target loading, or crate compilation.

## Dependencies
Dependencies are declared by TOML metadata rather than Rust `use` items; consumers are Cargo and the surrounding build/test infrastructure.

## Integration points
Integration point is triagebot automation for the Rust repository area covered by Miri.

## Risks
Key risks: schema drift or typo-level edits can break automation before runtime tests begin.

## Test/build signals
Build signal is manifest/config parsing by the owning tool; TOML syntax and referenced package metadata must remain valid.
