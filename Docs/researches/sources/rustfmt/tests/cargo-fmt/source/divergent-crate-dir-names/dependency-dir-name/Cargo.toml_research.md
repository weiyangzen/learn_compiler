# Research: sources/rustfmt/tests/cargo-fmt/source/divergent-crate-dir-names/dependency-dir-name/Cargo.toml

## Purpose
This Cargo manifest is a fixture for rustfmt/cargo-fmt integration tests. It declares package/workspace metadata and path relationships used to verify how cargo-fmt discovers crates and dependencies.

## Important APIs/Data Structures
- TOML sections/options observed here: [package], name, version, authors, edition, [dependencies], subdep-crate-name, indexmap, rusty-hook.
- The file is data, not executable code; its structure is consumed by Cargo or rustfmt configuration loading.

## Control Flow
There is no runtime control flow in the file. Test execution reads this manifest/config, merges it with command-line or discovered settings, and then formats the associated fixture crate or source file.

## Dependencies
Dependencies are expressed through TOML path/package/workspace entries when present. For rustfmt config files, dependencies are the formatter options that must be recognized by the config loader.

## Integration Points
The file integrates with the surrounding fixture directory and is reached by the cargo-fmt/rustfmt integration tests through manifest-path or config discovery.

## Risks
Path entries, package names, workspace membership, and option names are exact test inputs. Renaming directories or normalizing options without updating the corresponding tests can invalidate the fixture's intent.

## Test/Build Signals
A passing signal is that the relevant integration test can parse this TOML and produce the expected formatting/check output. Failures typically show up as Cargo manifest errors, rustfmt config errors, or changed CLI diagnostics.
