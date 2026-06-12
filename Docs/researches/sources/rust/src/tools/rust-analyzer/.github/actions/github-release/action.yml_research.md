# Research: sources/rust/src/tools/rust-analyzer/.github/actions/github-release/action.yml

## Purpose
This file declares a local GitHub Action used to publish rust-analyzer GitHub releases.

## Important APIs/Data Structures
Inputs are `token`, `name`, and `files`, all required. The action runs as a Docker action with image `Dockerfile`.

## Control Flow
When a workflow uses this action, GitHub builds/runs the Docker action and executes the JavaScript entrypoint packaged by the action image.

## Dependencies
It depends on GitHub Actions local-action semantics and the action directory's Dockerfile/package contents.

## Integration Points
`.github/workflows/release.yaml` invokes this action in the `Publish Release` step after downloading dist artifacts.

## Risks
The description still names wasmtime, suggesting copy/paste metadata. Docker-action startup depends on the action directory containing a valid Dockerfile not listed in this work item.

## Test/Build Signals
Release workflow success and uploaded GitHub release assets validate this action declaration.
