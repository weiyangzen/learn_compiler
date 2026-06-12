# Research: sources/rust/library/stdarch/.github/workflows/main.yml

## Purpose
This GitHub Actions workflow is the main CI entry point for stdarch. It checks style, documentation, verification tooling, cross-target tests, intrinsic tests, generated-code drift, selected Miri tests, and a final conclusion gate.

## Important APIs/Data Structures
- Jobs: `style`, `docs`, `verify`, `test`, `intrinsic-test`, `check-stdarch-gen`, `miri`, and `conclusion`.
- Matrix dimensions: target triple, OS image, profile (`dev`/`release`), and per-target options such as `test_everything`, `build_std`, `norun`, and `disable_assert_instr`.
- Environment switches: `PROFILE`, `NORUN`, `STDARCH_TEST_EVERYTHING`, `STDARCH_DISABLE_ASSERT_INSTR`, `NOSTD`, and `CARGO_UNSTABLE_BUILD_STD`.

## Control Flow
The workflow runs on pull requests and merge groups. Most jobs depend on `style`. The `test` job installs nightly Rust, configures targets or `rust-src`, exports matrix-derived environment flags, and dispatches either `ci/run.sh` for native/non-Linux/thumb targets or `ci/run-docker.sh` for Linux Docker targets. `intrinsic-test` similarly dispatches `ci/intrinsic-test-docker.sh`. Generator checks run cargo generators and require `git diff --exit-code`. Miri reads filters from `aarch64-miri-tests.txt`. The final `conclusion` job evaluates all dependency results and avoids skipped-job false positives with `if: !cancelled()`.

## Dependencies
The workflow depends on GitHub Actions hosted runners, nightly Rust, rustup components such as `rust-src`, `rustfmt`, and `miri`, Docker images under `ci/docker`, shell scripts in `ci`, cargo workspace crates, and `jq` in the conclusion step.

## Integration Points
This workflow ties together the shell scripts and crate manifests in this work item. It is the top-level automation that exercises `core_arch`, examples, intrinsic verification, docs, and target-specific feature-detection tests across Linux, macOS, Windows, no-std, wasm, GPU, and architecture emulator environments.

## Risks
The matrix is large and target-specific, so stale runner labels, missing Dockerfiles, or target tier changes can break unrelated changes. The final conclusion job must list every required job or failures can be missed. Comments show MIPS and Hexagon exclusions, so re-enabling those targets requires dependency and linker validation.

## Test/Build Signals
The workflow is itself the primary build signal. Passing CI means style, docs with warnings denied, automatic intrinsic verification, cross-target cargo test/build, intrinsic C/Rust comparison tests, generated-code drift checks, and selected Miri tests all succeeded.
