# Research: sources/llvm-project/third-party/update_benchmark.sh

## Purpose
Refreshes the vendored Google Benchmark subtree used by the LLVM project by deleting the existing `third-party/benchmark` directory, cloning `google/benchmark`, and stripping repository/build metadata that should not be kept in the LLVM vendor copy.

## Important APIs/data structures
`rm -rf`, `git clone`, and `find ... -delete` are the operative commands.  The script has no functions or reusable shell API; its only state is the current working directory and the hard-coded `benchmark` path.

## Control flow
It prints a warning, pauses for a single interactive confirmation with `read -p`, removes `benchmark`, clones from GitHub, removes `.git*` entries, then deletes nested `BUILD`, `BUILD.bazel`, and `WORKSPACE` files.

## Dependencies
Requires a POSIX-like shell, `git`, `find`, network access to GitHub, and permission to remove and recreate `benchmark` below the invocation directory.

## Integration points
This is a maintainer-side vendor update helper for LLVM's `third-party` area.  It intentionally prepares the subtree for LLVM's own build metadata by removing upstream Bazel workspace files.

## Risks
It is destructive and path-relative: running it from the wrong directory can remove the wrong `benchmark` path.  It also clones the default upstream branch rather than a pinned revision, so repeat runs may import different content.

## Test/build signals
No test is embedded.  Useful signals are a successful clone, absence of `.git*`, `BUILD`, `BUILD.bazel`, and `WORKSPACE` files under `benchmark`, and downstream LLVM/Bazel builds that consume the vendored benchmark tree.
