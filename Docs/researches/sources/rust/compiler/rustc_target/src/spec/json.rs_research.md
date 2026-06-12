# Research: sources/rust/compiler/rustc_target/src/spec/json.rs

## Purpose
Implements target specification JSON parsing, serialization, and JSON schema generation for `rustc_target`.

## Important APIs/Data Structures
Key APIs are `Target::from_json`, `impl ToJson for Target`, and `json_schema`. Data wrappers include `TargetSpecJson`, `TargetSpecJsonMetadata`, `TargetFamiliesJson`, `LinkSelfContainedComponentsWrapper`, `EndianWrapper`, and `ExternAbiWrapper`.

## Control Flow
`from_json` deserializes with path-aware errors into `TargetSpecJson`, seeds a `Target` from mandatory fields, forwards optional JSON fields into `TargetOptions`, validates alignment and `link-env`, canonicalizes `entry_abi` through `AbiMap`, then calls `update_from_cli` and `check_consistency`. Serialization clones the target, normalizes to CLI-facing fields, emits mandatory fields, and emits only non-default options, plus the dynamic `link-self-contained` key.

## Dependencies
Uses serde, schemars, `rustc_abi::Align`, local JSON `ToJson`, CRT object maps, and many target option enums from `crate::spec`.

## Integration Points
This is the bridge for custom target JSON, documentation/schema generation, and target round-trip output.

## Risks
`deny_unknown_fields` intentionally rejects stale JSON. Backward-compatible `crt-objects-fallback` and component-style `link-self-contained` parsing must remain coordinated with CLI normalization.

## Test/Build Signals
Signals include custom target JSON parsing tests, schema generation, unknown-field diagnostics, `link-env` validation, alignment error tests, and round-trip comparisons for target specs.
