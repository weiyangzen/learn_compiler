# Research: sources/rust/.github/FUNDING.yml

## Purpose
GitHub funding metadata for the Rust repository.

## Important APIs/Data Structures
Sets a single `custom` funding link to `rust-lang.org/funding`.

## Control Flow
GitHub reads the YAML metadata and displays funding links in repository UI.

## Dependencies
Depends on GitHub Sponsors/Funding file conventions.

## Integration Points
Connects repository UI to Rust project funding information.

## Risks
Invalid YAML or stale funding URL would break or misdirect the funding banner.

## Test/Build Signals
GitHub repository funding UI is the practical validation signal.
