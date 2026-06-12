# Research: sources/rust/src/tools/rustfmt/tests/config/disable_all_formatting.toml

## Purpose
Test configuration fixture for rustfmt. It sets `disable_all_formatting = true` to confirm rustfmt can pass input through without rewriting. The file is consumed with a Rust source fixture rather than executed directly.

## Important APIs/Data Structures
The data structure is TOML key/value configuration loaded into rustfmt `Config`; notable entries are `disable_all_formatting = true`.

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
