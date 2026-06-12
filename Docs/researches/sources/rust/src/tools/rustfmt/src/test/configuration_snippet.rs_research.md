# Research: sources/rust/src/tools/rustfmt/src/test/configuration_snippet.rs

## Purpose
This test file validates Rust code snippets embedded in `Configurations.md` and checks tracking issue links for unstable options.

## Important APIs/data structures
`ConfigurationSection` represents parsed documentation sections: code blocks, configuration names, and configuration values. `ConfigCodeBlock` stores the active config option/value and code block metadata. `CONFIGURATIONS_FILE_NAME` names the documentation file under test.

## Control flow
`get_code_blocks` scans `Configurations.md`, tracking config headings and values, extracting Rust code blocks, and ensuring every non-hidden option has documentation. `configuration_snippet_tests` formats each non-skipped code block and checks idempotence with `make_diff`. `check_unstable_option_tracking_issue_numbers` validates that tracking issue links end with the displayed issue number.

## Dependencies
It depends on rustfmt `Config`, `Session`, `Input`, diff reporting, documentation parsing via regexes, file I/O, and test helpers from the parent test module.

## Integration points
This is part of rustfmt's test suite and ties user-facing configuration documentation to actual formatter behavior and configuration option registration.

## Risks
The parser supports one explicit configuration value per code block and assumes specific Markdown heading formats. Documentation structure changes can break tests even when formatter behavior is unchanged.

## Test/build signals
The file itself defines the test signals: all documentation snippets must format idempotently unless skipped, documented option names must be unique and complete, and tracking issue links must match their displayed numbers.
