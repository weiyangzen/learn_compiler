# Research: sources/pahole/.github/scripts/build-debian.sh

## Purpose
This GitHub CI helper builds and installs pahole/dwarves inside a Debian Docker container. It supports phased execution for setup, one or more compiler build runs, and cleanup.

## Important APIs/data structures
Configuration comes from environment variables and positional phases: `DEBIAN_RELEASE`, `CONT_NAME`, `ENV_VARS`, `DOCKER_RUN`, `REPO_ROOT`, `ADDITIONAL_DEPS`, and selected phase names. Helper functions are `info`, `error`, and `docker_exec`.

## Control flow
The script defaults phases to `SETUP RUN CLEANUP`. `SETUP` pulls the Debian image, starts a privileged container with the repository mounted at `/build`, updates apt metadata, and installs build dependencies. `RUN` variants choose a compiler from the phase name, install it, mark the repository as a safe git directory, update submodules, configure CMake with `GIT_SUBMODULE=OFF`, run parallel `make`, and install into `../install`. `CLEANUP` stops and removes the container.

## Dependencies
It depends on Bash, Docker, Debian apt/aptitude, CMake, make, libz, libelf, libdw, git, pkgconf, and compiler packages. It sources `travis_wait.bash` from the same scripts directory.

## Integration points
`build.yml` invokes this script in GitHub Actions. It also provides a reusable local CI entry point when the same environment variables are supplied.

## Risks
The container runs privileged and with host networking, increasing CI blast radius. `docker_exec` expands `ENV_VARS` through shell word splitting, so callers must provide safe values. The script creates `build` and `install` without cleanup during `RUN`, so reruns in a reused workspace can collide. `error` is defined but unused.

## Test/build signals
Success is signaled by CMake configure, full `make`, and `make install` completing in each matrix compiler phase. Container cleanup success is a CI hygiene signal.
