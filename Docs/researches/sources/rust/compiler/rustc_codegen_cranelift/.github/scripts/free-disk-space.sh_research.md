# Research: sources/rust/compiler/rustc_codegen_cranelift/.github/scripts/free-disk-space.sh

## Purpose
This shell script frees disk space on CI Linux runners before expensive cg_clif jobs. It removes unused packages, Docker images, swap storage, and large preinstalled directories, then reports before/after disk usage.

## Important APIs/data structures
Key shell functions include `isX86`, `isGitHubRunner`, `printSeparationLine`, `getAvailableSpace`, `formatByteCount`, `printSavedSpace`, `printDF`, `removeUnusedFilesAndDirs`, `execAndMeasureSpaceChange`, `cleanPackages`, `cleanDocker`, and `cleanSwap`. The script uses arrays of apt package patterns and filesystem paths selected by runner environment.

## Control flow
The script enables `set -euo pipefail`, captures initial available space, prints `df -h`, runs package removal, Docker pruning, swap removal, and directory cleanup through `execAndMeasureSpaceChange`, prints final disk usage, and emits total saved space. GitHub-hosted and self-hosted/AWS CodeBuild paths diverge for packages and directories.

## Dependencies
It depends on Bash, `df`, `awk`, `numfmt`, `sudo`, `apt-get`, `docker`, and runner environment variables such as `RUNNER_ENVIRONMENT`, `AGENT_TOOLSDIRECTORY`, and `HOME`. It assumes Linux CI images with apt and standard GitHub Actions warning annotations.

## Integration points
GitHub workflows call this script before Linux abi-cafe runs. It is intended to reduce CI failures from low disk space when building sysroots and large targets.

## Risks
The script uses `sudo rm -rf` and broad path globs, so incorrect environment detection could remove useful tools on a runner. Package and image lists can become stale as hosted images change. `set -e` makes unexpected command failures abort unless guarded with `|| true` or warning fallbacks.

## Test/build signals
Signals include successful completion on GitHub-hosted Linux and CodeBuild-style runners, meaningful positive saved-space output, and later cg_clif build/test jobs avoiding disk exhaustion. Dry-run style validation would need a controlled runner because the script is destructive by design.
