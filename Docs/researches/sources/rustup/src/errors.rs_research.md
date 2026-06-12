# Research: sources/rustup/src/errors.rs

## Purpose

This module defines rustup's core error types and rich user-facing error messages for toolchain, component, target, download, filesystem, command, and metadata failures.

## Important APIs and Data Structures

`OperationError` erases `anyhow::Error` for retry integration. `UnknownComponentInfo` stores component name, description, and optional suggestion. `RustupError` is the primary `thiserror` enum, with variants for partial downloads, component conflicts/missing files, invalid toolchain names, checksum failures, unsupported manifests, unavailable targets/components, missing toolchains, broken proxies, IO, and settings/metadata problems. `NIGHTLY_COMPONENT_NOTE` is appended to nightly component availability messages.

## Control Flow

Most control flow is in formatting helpers. `component_unavailable_msg` requires a non-empty component slice, distinguishes single versus multiple unavailable components, chooses short names when all components share a target, and appends the nightly note for nightly toolchains. `unknown_components_msg` handles one or many unknown components, includes suggestions, and adds platform/build-std guidance for missing `rust-std` components on nightly. `suggest_message` formats optional target suggestions.

## Dependencies

It depends on dist types (`Channel`, `TargetTuple`, `ToolchainDesc`, `Component`, `Manifest`), toolchain name types, `platforms::Platform`, `url::Url`, `thiserror`, and standard IO/path/string formatting.

## Integration Points

The enum is used across config, install, dist, download, command execution, settings, and filesystem helpers. Many variants intentionally carry enough context for `anyhow::Context` chains while preserving precise top-level messages.

## Risks

Several helpers panic if called with empty collections, so callers must validate availability lists first. Error text is user-visible and often asserted in tests elsewhere, making wording changes compatibility-sensitive. Large enum variants are explicitly allowed.

## Test/Build Signals

There are no local unit tests in this file. Compile-time signal comes from exhaustive construction across modules, and runtime message behavior is indirectly covered by CLI and dist tests.
