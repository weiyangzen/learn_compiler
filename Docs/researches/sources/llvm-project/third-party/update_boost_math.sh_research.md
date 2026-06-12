# Research: sources/llvm-project/third-party/update_boost_math.sh

## Purpose
Refreshes the standalone Boost.Math vendor copy used by libc++ testing/support code by downloading a fixed Boost.Math release tarball and pruning directories that are not needed by LLVM's use.

## Important APIs/data structures
Important shell values are `SCRIPT_DIR`, `VERSION=1.89.0`, `BOOST_URL`, and `cleanup_tarball`.  The script uses `set -e`, `trap cleanup_tarball EXIT`, `wget`, `tar --strip-components=1`, and brace-expanded `rm -rf` pruning.

## Control flow
After an interactive confirmation it downloads `boost-${VERSION}.tar.gz`, removes and recreates `boost-math`, extracts the tarball into it, and removes CI, build, docs, examples, tests, tools, and other nonessential upstream directories.

## Dependencies
Requires Bash, `wget`, `tar`, network access to GitHub release archives, and shell brace expansion.  It is anchored to its own directory through `BASH_SOURCE[0]`, unlike the benchmark updater.

## Integration points
Feeds LLVM's `third-party/boost-math` subtree, keeping the subset small for libc++ consumers while preserving include/source layout from upstream Boost.Math.

## Risks
The `trap` cleanup uses plain `rm` and will fail noisily if the tarball was never created, although `set -e` mostly stops earlier failures.  Updating `VERSION` without validating the prune list can leave stale or missing required files.

## Test/build signals
Success is indicated by a populated `third-party/boost-math` tree with the unwanted upstream directories absent.  Downstream libc++/LLVM builds and tests that include Boost.Math headers are the meaningful validation.
