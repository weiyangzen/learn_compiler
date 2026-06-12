# Research: sources/rustfmt/src/test/configuration_snippet.rs

## Purpose
This test file validates Rust code snippets embedded in `Configurations.md` and checks unstable option tracking issue links.

## Important APIs/Data Structures
`ConfigurationSection` represents parsed documentation sections: code blocks, config option names, and config values. `ConfigCodeBlock` stores the active option/value and a Rust code block with its starting line. `configuration_snippet_tests`, `get_code_blocks`, and `check_unstable_option_tracking_issue_numbers` are the test entry points.

## Control Flow
`ConfigurationSection::get_section` scans lines for Rust fenced code blocks, `## \`name\`` headings, and `#### \`value\`` headings. `ConfigCodeBlock::extract` carries the previous config name, validates known config names, enforces one guide per option, and stops at the next code block. Each code block is formatted through a `Session`; parse errors and diffs are reported against documentation line numbers.

## Dependencies
It depends on filesystem and buffered reading, regexes, rustfmt test helpers, config override APIs, diff generation, session formatting, and output mismatch reporting.

## Integration Points
This test ties documentation examples to the formatter implementation, ensuring config snippets remain idempotent and every non-hidden config option has documentation.

## Risks
The parser assumes exact markdown heading/fence formats. It supports one explicit configuration setting per code block. The file includes Unicode in an error marker, so edits should preserve encoding. Documentation reorganization can break extraction even if code examples remain valid.

## Test/Build Signals
The embedded tests run all configuration snippets, require zero formatting failures, require documented options for all non-hidden config names, and verify tracking issue links end with their referenced issue number.
