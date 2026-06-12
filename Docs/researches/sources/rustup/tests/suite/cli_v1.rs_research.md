# Research: sources/rustup/tests/suite/cli_v1.rs

## Purpose
This file preserves compatibility coverage for rustup's older v1-style CLI behavior. It tests basic toolchain installation, defaults, update/list/remove operations, override handling, checksum failures, and `rustup run` behavior against v1-era command names and output expectations.

## Important APIs and Data Structures
- `CliTestContext` with scenarios such as `SimpleV1`, archive/date-specific v1 data, and checksum-corruption fixtures drives command execution.
- `Scenario` supplies old manifest layouts and version/date states.
- `rustup::test` helpers provide isolated rustup/cargo homes and command assertion methods.
- `std::fs` is used to inspect installed binary paths and override file side effects.
- `snapbox` snapshots embedded through the harness define stdout/stderr contracts.

## Control Flow
The first tests verify no-default proxy errors and expected proxy binaries after install. Installation tests cover channels, archives, and explicit versions, followed by setting defaults to existing toolchains. Update and list tests assert channel update behavior and installed toolchain rendering, including the `none` default case.

Removal tests uninstall toolchains and check error handling when removing an overridden toolchain. Checksum tests exercise manifest and installer hash mismatch failures. Override tests install overrides from channels, archives, and versions, prove overrides beat defaults, handle multiple directory overrides, change existing overrides, and remove overrides with or without defaults and with multiple active mappings. Final tests distinguish no-op updates when archive dates do not change, updates when dates do change, `rustup run`, and removing then reinstalling a toolchain.

## Dependencies
- V1 distribution scenarios and manifest fixtures in the rustup test harness.
- Async command execution through Tokio.
- Filesystem state under the isolated rustup home for verifying installed binaries and override cleanup.
- Exact CLI output strings for legacy command behavior.

## Integration Points
The file connects rustup's modern codebase to legacy user workflows. It checks that old command forms and persisted override/default semantics still map correctly to current internals, especially for installed toolchains, v1 manifest updates, and directory override precedence.

## Risks
- Compatibility tests may look redundant with modern CLI tests, but dropping them can miss regressions in legacy manifest parsing or old command aliases.
- Snapshot output is bound to v1 wording and may require careful migration if the compatibility surface intentionally changes.
- Override removal behavior is stateful and can regress if settings-file or directory matching logic changes.
- Bad checksum tests depend on fixture corruption accurately modeling failure paths.

## Test and Build Signals
Passing tests indicate that v1-era install/update/default/override workflows still function and that old manifests and checksum failures are handled. Failures point to regressions in legacy compatibility, override persistence, channel-date update logic, or proxy execution with old-style toolchain names.
