# Research: sources/rust/src/tools/rust-analyzer/.vscode/extensions.json

## Purpose
This VS Code configuration recommends extensions for developers working on rust-analyzer.

## Important APIs/Data Structures
The JSON file uses VS Code's `recommendations` array to list extension identifiers.

## Control Flow
VS Code reads this file when opening the workspace and prompts users to install recommended extensions.

## Dependencies
It depends on VS Code's workspace recommendation schema and extension marketplace identifiers.

## Integration Points
It supports local developer setup but is not used by CI build steps.

## Risks
Stale extension IDs reduce usefulness. Recommendations can influence editor behavior but do not enforce tool versions.

## Test/Build Signals
There is no build signal; validation is through VS Code showing the expected recommendations.
