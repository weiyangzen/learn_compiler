# Research: sources/rustup/tests/suite/cli_paths.rs

## Purpose
This file tests rustup installer and uninstaller behavior for modifying user PATH configuration. Unix tests focus on shell startup files and cargo environment scripts; Windows tests focus on the user PATH registry value, including non-Unicode data handling.

## Important APIs and Data Structures
- `INIT_NONE` is the shared rustup-init command shape: `rustup-init -y --default-toolchain none`, avoiding default toolchain unpacking while testing path edits.
- The Unix module defines `FAKE_RC`, `DEFAULT_EXPORT`, and helper functions `source` and `non_posix_source` to model existing shell configuration and legacy rustup path snippets.
- `CliTestContext` and `Scenario::Empty` provide isolated home, cargo, and rustup locations.
- `rustup::utils::raw::write_file` writes shell profile fixtures.
- Windows tests use `RegistryGuard`, `USER_PATH`, `get_path`, and `windows_registry::Value` to isolate and inspect registry PATH mutations.

## Control Flow
Unix tests create or omit startup files, run `rustup-init`, then inspect file contents. They verify creation of `.cargo/env`, `.profile`, `.zshenv`, modification of existing bash files, idempotency when running installer twice, handling files without trailing newlines, and `ZDOTDIR` resolution both from the environment and by invoking zsh. Uninstall tests install first, run `rustup self uninstall`, and verify rustup source lines or legacy PATH exports are removed unless `--no-modify-path` is passed.

Windows tests run the same installer command under a registry guard, check that the cargo bin directory is inserted into the user PATH, then check that uninstall removes it. A dedicated test writes malformed UTF-16 bytes to PATH and verifies rustup preserves the original bytes while prepending and later removing the cargo path.

## Dependencies
- Platform conditionals split Unix and Windows implementations.
- The self-update/install path is a prerequisite because these tests exercise `rustup-init` and `rustup self uninstall` end-to-end.
- Unix zsh tests optionally depend on a callable `zsh`; missing zsh causes one test to return early.
- Windows tests depend on the registry helper abstractions in the rustup test module.

## Integration Points
The file covers installer integration with shell profile discovery, default cargo home formatting, `CARGO_HOME`, `SHELL`, `ZDOTDIR`, legacy rustup profile entries, `--no-modify-path`, and Windows registry persistence. It also cross-checks installer and uninstaller symmetry so path entries added by one path are removable by the other.

## Risks
- Running Unix read-only profile tests as root can invalidate permission expectations.
- Exact shell-file content comparisons are intentionally strict and can fail on harmless formatting changes.
- zsh discovery behavior is environment-sensitive.
- Registry tests are Windows-specific and require isolation through guards to avoid mutating real user PATH state.
- Legacy cleanup tests encode compatibility with old `source` and direct `export PATH` snippets, so removing these branches can break upgrades for existing users.

## Test and Build Signals
Passing tests show that install/uninstall correctly amend user PATH configuration, remain idempotent, preserve unrelated shell content, respect `--no-modify-path`, and handle platform-specific path storage. Failures are strong signals for installer regressions, especially around profile-file selection, default `$HOME/.cargo` rendering, zsh handling, registry encoding, or legacy cleanup.
