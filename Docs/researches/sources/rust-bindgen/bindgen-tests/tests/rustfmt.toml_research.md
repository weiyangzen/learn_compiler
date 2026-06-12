# Research: sources/rust-bindgen/bindgen-tests/tests/rustfmt.toml

## Purpose

This file configures rustfmt behavior for Rust sources under the bindgen tests area. It keeps formatting consistent for test code and generated or checked-in Rust snippets by setting doc attribute normalization, line width, and binary-operator wrapping style.

## Important APIs/Data Structures

The file is TOML configuration consumed by rustfmt, not executable Rust code. Its important keys are:

- `normalize_doc_attributes = true`: asks rustfmt to normalize documentation attributes when formatting.
- `max_width = 80`: constrains formatted output to an 80-column target where rustfmt can apply wrapping.
- `binop_separator = "back"`: places binary operators at the end of wrapped lines rather than at the start of continuation lines.

These settings are data inputs to the rustfmt formatter. There are no functions, structs, enums, or runtime APIs defined in this file.

## Control Flow

There is no runtime control flow. The effective flow is tool-driven:

1. rustfmt discovers or is invoked with this `rustfmt.toml` configuration.
2. rustfmt parses the three TOML keys.
3. rustfmt applies these options while formatting Rust files in the applicable directory scope.

The configuration only affects formatter behavior during formatting commands; it does not participate in compilation or test execution.

## Dependencies

- Tool dependency: rustfmt must understand the configured options.
- Configuration format dependency: TOML syntax must remain valid.
- Repository dependency: the file's effect depends on rustfmt being run from a path where this configuration is discovered, or being explicitly passed to rustfmt.

The file does not depend on Cargo packages, bindgen libraries, clang, or the Rust test harness.

## Integration Points

- Integrates with developer formatting workflows for the bindgen tests directory.
- Integrates with CI if CI runs `cargo fmt`, `rustfmt`, or formatting checks that discover this file.
- Influences formatting of nearby Rust test sources, including quickchecking tests and any generated fixture code that is checked after formatting.
- Helps keep style expectations local to the test suite without requiring the entire repository to share the same rustfmt policy.

## Risks

- `normalize_doc_attributes` has historically depended on rustfmt/nightly option support in some Rust toolchain periods. If the active rustfmt version does not support the option, formatting may fail or warn depending on tool behavior.
- Local configuration can diverge from repository-wide formatting expectations, causing different output depending on invocation directory.
- `max_width = 80` may cause more aggressive wrapping than nearby code expects if other parts of the repository use a wider line limit.
- `binop_separator = "back"` is a style-sensitive choice; changing it would produce broad formatting churn in expressions with wrapped binary operators.
- Because the file is small, accidental deletion or relocation may silently change formatting behavior for many test files.

## Test/Build Signals

- Build signal: this file does not affect Rust compilation directly.
- Formatting signal: a rustfmt check should pass when the active formatter supports the specified keys and nearby Rust files are formatted accordingly.
- CI signal: failures would most likely appear in formatting jobs, not unit tests.
- Syntax signal: TOML parsing must succeed; malformed keys or values would break rustfmt configuration loading.
- Compatibility signal: rustfmt version compatibility is the main external signal to watch, especially for `normalize_doc_attributes`.
