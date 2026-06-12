# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_invalid_path/clippy.toml

## Purpose
This Clippy TOML fixture configures the `toml invalid path` scenario. It is consumed beside its sibling UI test file to verify that Clippy honors configuration loaded from `clippy.toml`.

## Important APIs/Data Structures
- `Configuration key \`path\` with value \`"bool"\``
- `Configuration key \`path\` with value \`"std::process::current_exe"\``
- `Configuration key \`path\` with value \`""\``
- `Configuration key \`path\` with value \`"std::result::Result::Err"\``
- `Configuration key \`path\` with value \`"std::current_exe"\``
- `Configuration key \`allow-invalid\` with value \`true\``
- `Inline comments document fixture intent, including: "negative test"`

## Control Flow
- `The test harness discovers this \`clippy.toml\` through the fixture directory layout before invoking Clippy on the paired Rust test.`
- `Clippy parses the key/value entries, maps them into lint configuration, then emits diagnostics or suppressions in the companion source according to those values.`
- `Duplicate key coverage is deliberate here for \`path\` and should remain aligned with the expected configuration diagnostic.`

## Dependencies
- `Clippy configuration loader`
- `TOML parser used by Clippy tests`
- `Sibling UI fixture source and expected stderr/fixed outputs`

## Integration Points
- `Integrated by the Clippy UI test runner through the directory-local configuration lookup.`
- `Changes affect only tests that execute from this fixture directory or subconfiguration directory.`

## Risks
- `Renaming keys can invalidate the fixture by switching from the intended lint behavior to an unknown-key or default-behavior case.`
- `Threshold changes often alter both lint emission and suggestion text, so expected UI output must be regenerated when values move.`
- `The duplicated-key shape may be intentional; normalizing it away would remove the behavior being tested.`

## Test/Build Signals
- `Primary signal is a Clippy UI test run for this fixture directory.`
- `Expected \`.stderr\` and \`.fixed\` files adjacent to the source, when present, are the compatibility oracle for this config.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_invalid_path/clippy.toml`
- `extension: .toml`
- `line_count: 17`
- `byte_count: 273`
- `path = "bool"`
- `path = "std::process::current_exe"`
- `path = ""`
- `path = "std::result::Result::Err"`
- `path = "std::current_exe"`
- `allow-invalid = true`
- `first_comment: negative test`
