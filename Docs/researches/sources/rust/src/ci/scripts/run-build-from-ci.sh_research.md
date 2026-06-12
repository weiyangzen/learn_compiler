# Research: sources/rust/src/ci/scripts/run-build-from-ci.sh

## Purpose
This script is the GitHub Actions entry point that starts a Rust CI build from the repository checkout.

## Important APIs/Data Structures
It exports `CI=true` and `SRC=.`. It registers `problem_matchers.json` and uses optional `IMAGE` to choose between direct `src/ci/run.sh` and Docker `src/ci/docker/run.sh`.

## Control Flow
The script sources shared helpers, registers GitHub problem matchers, removes any preexisting rustup installation, then dispatches to the direct runner or Docker runner depending on `IMAGE`.

## Dependencies
It depends on GitHub Actions command syntax, rustup, shell environment from `jobs.yml`, and either host or Docker CI runner scripts.

## Integration Points
This is the bridge from workflow YAML to Rust's custom CI orchestration. `setup-environment.sh` may set `IMAGE` before this script runs.

## Risks
Removing rustup is broad but intended to avoid cargotest auto-detection interference. Wrong `IMAGE` selection changes the entire execution path.

## Test/Build Signals
Signals are the problem matcher registration line, successful rustup uninstall or ignored failure, and invocation of the intended build runner.
