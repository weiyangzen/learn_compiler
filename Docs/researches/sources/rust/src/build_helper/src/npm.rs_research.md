# Research: sources/rust/src/build_helper/src/npm.rs

## Purpose

This module installs JavaScript dependencies for bootstrap-managed tooling by running Yarn in an output directory while preserving the source lockfile contract.

## Important APIs and Data Structures

The public API is `install(src_root_path, out_dir, yarn) -> Result<PathBuf, io::Error>`. It copies `package.json` and `yarn.lock`, invokes `yarn install --frozen-lockfile`, checks whether `yarn.lock` changed unless `BOOTSTRAP_SKIP_YARN_LOCK_CHECK` is set, and returns the output `node_modules` path.

## Control Flow

Callers pass the source root, output directory, and yarn executable. The function copies the manifest/lockfile, spawns Yarn with `current_dir(out_dir)`, waits for exit status, converts spawn or nonzero failures into `io::Error`, then compares lockfiles to catch frozen-lockfile violations.

## Dependencies

It depends on filesystem copy/read APIs, process spawning, the external Yarn executable, source `package.json`/`yarn.lock`, and the `BOOTSTRAP_SKIP_YARN_LOCK_CHECK` environment variable.

## Integration Points

Bootstrap tooling that needs npm packages can keep dependency installation out of the source tree and inside the build output directory. The returned `node_modules` path is the integration handle for later tool execution.

## Risks

External command availability and network/cache state can fail builds. The bypass environment variable weakens lockfile integrity. Error messages are printed to stderr and then wrapped, so callers need to preserve context. A modified lockfile despite `--frozen-lockfile` indicates a tooling bug or Yarn behavior change.

## Test and Build Signals

Signals are successful Yarn install in `out_dir`, unchanged lockfile comparison, created `node_modules`, and clear failures when Yarn is missing, exits nonzero, or mutates the lockfile.
