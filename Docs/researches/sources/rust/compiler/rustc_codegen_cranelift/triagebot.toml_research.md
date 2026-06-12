# Research: sources/rust/compiler/rustc_codegen_cranelift/triagebot.toml

## Purpose
This file configures Rust triagebot behavior for the cg_clif repository subset, specifically issue-link handling.

## Important APIs/Data Structures
It declares the `[issue-links]` table. The comment says the intent is to prevent uncanonicalized issue links so links do not accidentally target the wrong repository.

## Control Flow
There is no runtime control flow. Triagebot reads the TOML configuration when processing repository events.

## Dependencies
It depends on the external Rust triagebot service and its `issue-links` configuration schema.

## Integration Points
The file integrates repository automation with pull request and issue comment validation.

## Risks
Because the table has no visible options in this file, behavior depends on triagebot defaults for that section. Schema changes in triagebot could make the config ineffective or invalid.

## Test/Build Signals
Signals come from triagebot checks on pull requests or comments that contain issue references. It has no local build signal.
