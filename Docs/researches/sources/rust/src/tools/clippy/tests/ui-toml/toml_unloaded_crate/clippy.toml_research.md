# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_unloaded_crate/clippy.toml

## Purpose
This Clippy TOML fixture configures the `toml unloaded crate` scenario. It is consumed beside its sibling UI test file to verify that Clippy honors configuration loaded from `clippy.toml`.

## Important APIs/Data Structures
- `Configuration key \`path\` with value \`"regex::Regex::new_"\``
- `Configuration key \`path\` with value \`"regex::Regex_::new"\``
- `Configuration key \`path\` with value \`"regex_::Regex::new"\``
- `Inline comments document fixture intent, including: "The first two \\`disallowed-methods\\` paths should generate warnings, but the third should not."`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_unloaded_crate/clippy.toml`
- `extension: .toml`
- `line_count: 10`
- `byte_count: 251`
- `path = "regex::Regex::new_"`
- `path = "regex::Regex_::new"`
- `path = "regex_::Regex::new"`
- `first_comment: The first two \`disallowed-methods\` paths should generate warnings, but the third should not.`
