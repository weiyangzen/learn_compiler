# Research: sources/rust/src/tools/rust-analyzer/.github/actions/github-release/main.js

## Purpose
This JavaScript action creates or replaces a GitHub release and uploads matching dist files as release assets.

## Important APIs/Data Structures
Inputs are `files`, `name`, and `token`. Environment variables include `GITHUB_REPOSITORY` and `HEAD_SHA`. Core functions are `runOnce`, `runWithRetry`, and `run`.

## Control Flow
`runOnce` reads inputs, creates Octokit, deletes an existing release with the same tag, force-updates or creates the `nightly` tag for nightly releases, creates a new release, expands the file glob, deletes same-named existing assets for retries, and uploads each asset. `runWithRetry` retries transient failures with randomized exponential backoff.

## Dependencies
It depends on Node packages `@actions/core`, `@actions/github`, and `glob`, plus Node `path` and `fs`.

## Integration Points
The release workflow calls this after assembling all dist artifacts. It publishes both dated release tags and the `nightly` prerelease.

## Risks
Deleting a release before upload is destructive if subsequent upload fails. Nightly tag creation catches all errors and then attempts tag creation, which may not handle every failure mode. Asset upload loops use matching basenames only.

## Test/Build Signals
Action logs include input values, release deletion/creation, nightly tag updates, and upload messages. Workflow failure is signaled through `core.setFailed`.
