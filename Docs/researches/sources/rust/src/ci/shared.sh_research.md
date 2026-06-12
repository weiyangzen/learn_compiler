# Research: sources/rust/src/ci/shared.sh

## Purpose
This sourced shell library provides shared CI helpers for retries, platform detection, GitHub Actions command files, branch/commit introspection, release channel parsing, and stage0 value parsing.

## Important APIs/Data Structures
It exports `MIRRORS_BASE` and defines `retry`, `isCI`, `isGitHubActions`, `isSelfHostedGitHubActions`, `isMacOS`, `isWindows`, `isLinux`, `isKnownToBeMingwBuild`, `isCiBranch`, `ciBaseBranch`, `ciCommit`, `ciCheckoutPath`, `ciCommandAddPath`, `ciCommandSetEnv`, `releaseChannel`, and `parse_stage0_file_by_key`.

## Control Flow
Most functions validate their argument count, branch on GitHub Actions environment variables, and either echo requested values or append to GitHub command files. `retry` loops up to five attempts with increasing sleep.

## Dependencies
It depends on Bash, GitHub Actions variables and files, `awk` for stage0 parsing, and a caller-defined `ci_dir` for channel/stage0 paths.

## Integration Points
Nearly every host CI script sources this file for consistent runner detection, environment mutation, release channel selection, and retry behavior.

## Risks
The file is meant to be sourced and has an invalid shebang to prevent direct execution. Some helpers exit the caller on misuse or when run outside CI.

## Test/Build Signals
Signals are correct environment file updates, reliable platform branches, and expected retry behavior in scripts that source it.
