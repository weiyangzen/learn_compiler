# Research: sources/pahole/.github/scripts/build-pahole.sh

## Purpose
This CI helper builds the current pahole checkout and a baseline branch, installing each into separate prefixes so later steps can compare generated BTF function data.

## Important APIs/data structures
Key variables are `GITHUB_WORKSPACE`, `BASELINE`, and exported `SHA`. The `restore` trap checks out the original short SHA and updates submodules when the script exits.

## Control flow
The script enters the workspace, marks it safe for git, initializes submodules, configures a static-library build under `build`, compiles and installs to `install`, saves the current commit, installs an exit trap, fetches the baseline branch from origin, checks it out, updates submodules, configures `build.<baseline>`, compiles, and installs to `install.<baseline>`.

## Dependencies
It depends on Bash, git, CMake, make, compilers, and all pahole build dependencies. It assumes origin has the requested baseline branch.

## Integration points
`vmtest.yml` calls this before kernel build. `compare-functions.sh` later prepends `install.<baseline>/usr/local/bin` to use baseline `pahole`/`pfunct` for comparison.

## Risks
The script mutates the working tree by checking out the baseline branch, relying on the trap to restore the original commit. If the process is killed hard, the workspace may remain on the baseline. `git checkout $SHA` uses a short hash, which is normally fine but less robust than a full commit id. Build directories can retain stale CMake state across reruns.

## Test/build signals
Success is indicated by current and baseline CMake configure, parallel build, and install steps completing, with the workspace restored by the trap.
