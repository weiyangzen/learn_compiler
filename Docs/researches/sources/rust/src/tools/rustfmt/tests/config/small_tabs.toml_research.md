# Research: sources/rust/src/tools/rustfmt/tests/config/small_tabs.toml

## Purpose
Test configuration fixture for rustfmt. It uses a small tab/indent configuration to stress width and indentation calculations. The file is consumed with a Rust source fixture rather than executed directly.

## Important APIs/Data Structures
The data structure is TOML key/value configuration loaded into rustfmt `Config`; notable entries are `max_width = 100`, `comment_width = 80`, `tab_spaces = 2`, `newline_style = "Unix"`, `brace_style = "SameLineWhere"`, `fn_params_layout = "Tall"`, `trailing_comma = "Vertical"`, `indent_style = "Block"`, `reorder_imports = false`, `format_strings = true`.

## Control Flow
The test harness locates this TOML file, merges it with rustfmt defaults, and formats the paired source fixture with those options. There is no runtime control flow inside the file.

## Dependencies
Depends on rustfmt configuration parsing and whichever source fixture references the config name. It has no code dependencies.

## Integration Points
Integrates with `read_config`/fixture discovery in rustfmt tests and affects comparisons against expected formatted output.

## Risks
Risks are option renames, default-value changes that make the fixture redundant, or stale issue-specific settings that no longer exercise the intended path.

## Test/Build Signals
Build signal is successful config parsing and matching formatted output in the associated rustfmt fixture test.
