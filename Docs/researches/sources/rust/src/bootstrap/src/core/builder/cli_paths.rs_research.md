# Research: sources/rust/src/bootstrap/src/core/builder/cli_paths.rs

## Purpose

This file handles command-line path matching for bootstrap steps. It was extracted from the larger builder module to isolate the logic that maps inputs like `x test tests/ui`, `x check compiler`, or aliases such as `tests` onto registered `StepDescription` rules.

Its responsibilities are to remap special user-facing paths, resolve CLI paths relative to the source tree, match paths to `ShouldRun` path sets, preserve CLI order when multiple steps match, execute matched steps through `StepDescription::maybe_run`, and report useful errors for unmatched paths.

## Important APIs/Data Structures

`PATH_REMAP` is a static table of special CLI aliases. It maps `rust-analyzer-proc-macro-srv` to the actual proc-macro server CLI path and expands `tests` into the individual test suite paths that should behave like `tests/*`.

`remap_paths(paths: &mut Vec<PathBuf>)` applies `PATH_REMAP` in place. It trims leading and trailing separators so `tests` and `tests/` match the same rule, removes matched original entries, and appends replacement paths.

`CLIStepPath` stores a CLI path plus a `will_be_executed` flag. The flag lets matching code track which requested paths have been consumed by a step. Its custom `Debug` prints only the path, producing cleaner error output.

`StepExtra` pairs a `StepDescription` with the evaluated `ShouldRun` path rules for that step. `StepToRun` records the step, matched `PathSet`s, and a sort index used to approximate user CLI order during execution.

`match_paths_to_steps_and_run(builder, step_descs, paths)` is the main API. It is called by `Builder::run_step_descriptions` in `mod.rs`.

## Control Flow

The function first evaluates every step's `should_run` function into a list of `StepExtra` values. It then rejects incompatible `rust.download-rustc` usage for `dist` and `install`, and asserts every step has at least one path set.

If no paths were supplied, or `include_default_paths` is enabled, it runs all default steps using each step's full registered path sets.

For explicit paths, it resolves each path relative to `builder.src` when possible. Existing relative paths are relocated under the source directory, absolute paths are stripped back to source-relative form when they are under `builder.src`, and non-existing paths are kept as originally supplied because they may be aliases.

After path resolution, `remap_paths` expands special aliases. Suite paths are handled first: if a requested path falls under a `ShouldRun` suite path, that suite step is run immediately and the path is removed from further matching.

Remaining paths are converted to `CLIStepPath`. For each step, `ShouldRun::pathset_for_paths_removing_matches` marks matched CLI paths and returns the matching path sets. The code records the earliest original CLI index whose path was consumed by that step, stores `StepToRun`, then sorts all matched steps by that index to preserve user order as much as possible.

Finally it calls `maybe_run` for every nonempty matched step. Any path not marked `will_be_executed` becomes an error with help text pointing to verbose `x.py <kind> --help`.

## Dependencies

This file depends on the builder module's `Builder`, `Kind`, `PathSet`, `ShouldRun`, and `StepDescription` types. It also relies on `StepDescription::maybe_run`, `ShouldRun::is_suite_path`, and `ShouldRun::pathset_for_paths_removing_matches` from `mod.rs`.

It uses standard path APIs for absolute path resolution, prefix stripping, separator normalization, existence checks, and `PathBuf` manipulation. Error exits use the crate-level `exit!` macro.

The remapping table encodes knowledge of Rust bootstrap source layout, especially test suite directories and the rust-analyzer proc-macro server path.

## Integration Points

`Builder::execute_cli` and `Builder::run_default_doc_steps` flow into this module via `run_step_descriptions`. The file is therefore the bridge between parsed bootstrap subcommands/paths and concrete step execution.

Step implementations integrate by registering paths through `Step::should_run` using `ShouldRun` methods. Any change to path matching semantics affects all `build`, `check`, `test`, `doc`, `dist`, `install`, `run`, `setup`, and other command kinds described in `Builder::get_step_descriptions`.

Snapshot tests in `cli_paths/tests.rs` exercise this file through `Builder::execute_cli` with a logging hook, making command-line path behavior observable without executing expensive build steps.

## Risks

Path matching deliberately supports both suffix and prefix matching through `PathSet` behavior in `mod.rs`. That makes aliases ergonomic but can create ambiguous matches if new step paths overlap poorly.

The ordering algorithm uses mutation of `CLIStepPath` flags and a lookup against paths no longer present in the unmatched list. It preserves CLI order approximately, but multi-path steps and aliases can make the chosen sort index non-obvious.

Existing-path resolution depends on the local filesystem under `builder.src`; aliases or missing submodules remain unresolved. This is necessary, but it means behavior can differ when paths exist or do not exist.

`PATH_REMAP` changes user input before normal matching. Adding broad remaps can cause multiple steps to run unexpectedly or make an input impossible to use as a literal path.

Default steps run before explicit path matching when `include_default_paths` is set. Combined with explicit paths this can produce more work than users expect.

## Test/Build Signals

The primary test signal is the snapshot suite in `cli_paths/tests.rs`, which captures rendered step selections for many `x.py` command lines. Any intentional behavior change needs snapshot updates.

Runtime signals include helpful unmatched-path errors, correct expansion of `x test tests`, correct suite handling for paths like `tests/ui/...`, stable execution ordering for multiple CLI paths, and correct failure for incompatible `rust.download-rustc` with `dist` or `install`.

A build signal for this file is that step registration assertions pass: every described step must return at least one `ShouldRun` path set, even if it uses `never()`.
