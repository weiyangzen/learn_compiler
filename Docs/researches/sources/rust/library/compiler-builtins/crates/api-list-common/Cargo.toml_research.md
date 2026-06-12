# Research: sources/rust/library/compiler-builtins/crates/api-list-common/Cargo.toml

## Purpose
Defines Cargo package metadata for the `api-list-common` crate in the compiler-builtins workspace.

## Important APIs/Data Structures
The manifest contains a `[package]` table with crate name, workspace-inherited version, edition, and other package metadata as provided by the workspace.

## Control Flow
There is no runtime control flow. Cargo reads this manifest to configure compilation and metadata for the crate.

## Dependencies
The listed file contains no explicit dependency table, so dependency resolution is either empty or inherited/configured elsewhere in the workspace.

## Integration Points
Participates in compiler-builtins tooling around API list generation or comparison. Its workspace inheritance ties it to the broader compiler-builtins Cargo configuration.

## Risks
Manifest drift can break workspace builds or publishing metadata. Because the file is minimal, accidental removal of workspace-inherited fields would be the main risk.

## Test/Build Signals
`cargo metadata` or workspace checks should parse the manifest successfully. Package-specific builds should confirm the crate is discoverable with the intended workspace settings.
