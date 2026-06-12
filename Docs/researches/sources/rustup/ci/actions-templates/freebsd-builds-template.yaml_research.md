# Research: sources/rustup/ci/actions-templates/freebsd-builds-template.yaml

## Purpose

This template defines FreeBSD build jobs for main/release-style branches and stable branch validation.

## Important APIs and Data Structures

Important structures are filtered job names `build-freebsd-main` and `build-freebsd-stable`, branch/event `if` conditions, checkout with tags, `vmactions/freebsd-vm@v1`, FreeBSD 13.2, package preparation, non-root `tester` user creation, and `ci/freebsd/script.bash` execution.

## Control Flow

Generation removes lines tagged for the opposite branch class. At runtime the job checks out sources, fetches tags, starts a FreeBSD VM, installs build prerequisites, creates a non-root user, and runs the FreeBSD build script.

## Dependencies

It depends on GitHub Actions, the FreeBSD VM action, FreeBSD packages (`git`, `gmake`, `bash`, `sudo`, `cmake-core`, `llvm-devel-lite`, `rust-bindgen-cli`), and repository CI scripts.

## Integration Points

The template integrates with the generated CI workflow and validates rustup behavior on FreeBSD outside the Linux/macOS/Windows matrix.

## Risks

Risks include VM action instability, FreeBSD package name changes, permission problems after `chown`, and stable/main skip filters producing wrong job conditions.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
