# Research: sources/rust/src/ci/docker/host-x86_64/pr-check-1/validate-toolstate.sh

## Purpose

This PR-check script validates toolstate publishing logic without actually publishing production state.

## Important APIs and Data Structures

Its interface is the `publish_toolstate.py` invocation against a shallow clone of the rust-toolstate repository and the current repository's toolstate JSON.

## Control Flow

The script clones `rust-lang-nursery/rust-toolstate`, enters it, runs the publish toolstate script with the cloned HEAD and local toolstate input, then returns to the original directory.

## Dependencies

It depends on bash, git, Python 3, network access to GitHub, `src/tools/publish_toolstate.py`, and expected toolstate file paths/env vars.

## Integration Points

`pr-check-1` uses this to catch toolstate schema or publishing regressions before merge.

## Risks

Network cloning can fail. The nursery repository name/path is a hard dependency. Changes in publish script arguments or toolstate schema must update this validator.

## Test and Build Signals

Signals are successful clone and publish script dry validation in PR CI.
