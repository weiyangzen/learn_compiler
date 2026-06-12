# Research: sources/rust/src/ci/scripts/dump-environment.sh

## Purpose
This script prints diagnostic information about the CI environment to aid debugging.

## Important APIs/Data Structures
It uses shared platform helpers and prints sorted environment variables, disk usage, largest working-directory entries, and macOS-specific security/performance status.

## Control Flow
After sourcing `shared.sh`, it prints `printenv | sort`, `df -h`, `du` size summaries, and, on macOS, runs `csrutil`, `spctl`, `DevToolsSecurity`, and `mdutil`.

## Dependencies
It depends on common Unix tools and macOS diagnostic commands when applicable.

## Integration Points
CI workflows can run it early to capture runner state before build steps mutate the environment.

## Risks
Environment dumps can expose sensitive variable names or non-secret metadata. Large directories can make `du` expensive.

## Test/Build Signals
There is no pass/fail build validation beyond command success; useful signals are diagnostic log sections for environment, disk, and runner configuration.
