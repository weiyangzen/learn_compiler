# Research: sources/rust/src/tools/clippy/tests/ui-toml/duplicated_keys_deprecated_2/clippy.toml

## Purpose
This Clippy TOML fixture configures the `clippy` scenario. It is consumed beside its sibling UI test file to verify that Clippy honors configuration loaded from `clippy.toml`.

## Important APIs/Data Structures
- `Configuration key \`cyclomatic-complexity-threshold\` with value \`3\``
- `Configuration key \`cognitive-complexity-threshold\` with value \`4\``
- `Inline comments document fixture intent, including: "This is the deprecated name for cognitive-complexity-threshold"`

## Control Flow
- `The test harness discovers this \`clippy.toml\` through the fixture directory layout before invoking Clippy on the paired Rust test.`
- `Clippy parses the key/value entries, maps them into lint configuration, then emits diagnostics or suppressions in the companion source according to those values.`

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

## Test/Build Signals
- `Primary signal is a Clippy UI test run for this fixture directory.`
- `Expected \`.stderr\` and \`.fixed\` files adjacent to the source, when present, are the compatibility oracle for this config.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/duplicated_keys_deprecated_2/clippy.toml`
- `extension: .toml`
- `line_count: 4`
- `byte_count: 191`
- `cyclomatic-complexity-threshold = 3`
- `cognitive-complexity-threshold = 4`
- `first_comment: This is the deprecated name for cognitive-complexity-threshold`
