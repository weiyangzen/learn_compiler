# Research: sources/rustup/src/cli/errors.rs

## Purpose

`errors.rs` defines CLI-specific error variants and a helper for suggesting likely channel names. These errors are used where the CLI layer needs user-facing messages that are not core rustup distribution errors.

## Important APIs and Data Structures

- `CliError` is a `thiserror::Error` enum.
- Variants include `NoExeName`, `NotSelfInstalled`, `ReadDirError`, and `WindowsUninstallMadness`.
- `maybe_suggest_toolchain()` lowercases a bad name, recognizes two-part version numbers, and suggests close matches to `stable`, `beta`, or `nightly`.
- The suggestion helper uses a lazily compiled `Regex` and Damerau-Levenshtein distance.

## Control Flow

Most behavior is in error formatting through the derive macro. `maybe_suggest_toolchain()` first checks for a `major.minor` version and recommends adding a patch component, then scores valid channel names with a maximum edit distance of three and returns the best suggestion if one exists.

## Dependencies

The module depends on `std::io`, `PathBuf`, `LazyLock`, `regex`, `strsim`, and `thiserror`. It is consumed by the entry point, rustup CLI mode, and self-update/uninstall paths in this source subset.

## Integration Points

`NoExeName` is returned when the executable name cannot be determined. `NotSelfInstalled` protects self-update and uninstall operations when `CARGO_HOME/bin/rustup` is absent. `ReadDirError` wraps directory iteration failures during uninstall. Windows uninstall cleanup can use `WindowsUninstallMadness`.

## Risks

Error text is part of CLI UX and may be snapshot-tested. Suggestion logic can be misleading for short strings, which is why it uses a strict distance threshold. The helper is private here; if expected elsewhere, changes need matching call-site wiring.

## Test and Build Signals

Signals include compile-time validation of error formatting, CLI tests for missing executable name or self-installed binary checks, uninstall tests covering directory read failures, and parser tests that verify typo and partial-version suggestions where the helper is used.
