# Research: sources/rustup/ci/actions-templates/macos-builds-template.yaml

## Purpose

This template defines separate macOS x86_64 and aarch64 build jobs with deployment target settings, release artifact upload, link sanity checks, and optional deployment.

## Important APIs and Data Structures

Important structures include generated `build-macos-x86_64` and `build-macos-aarch64`, `MACOSX_DEPLOYMENT_TARGET`, runner selection (`macos-15-intel` or `macos-latest`), target matrix, `LZMA_API_STATIC`, `ci/run.bash`, `otool -L` checks, artifact upload, AWS deployment, and cache purge.

## Control Flow

Generation filters architecture-specific lines. Runtime flow checks out sources, installs stable and target, runs dev/release builds, verifies release binaries do not link against `/usr/local`, uploads artifacts, and deploys on protected branch pushes.

## Dependencies

It depends on GitHub macOS runners, rustup/Cargo, Xcode/linker tooling, `otool`, Homebrew AWS CLI installation, AWS credentials/OIDC, and repository deploy scripts.

## Integration Points

The template integrates with macOS release artifact creation and the generated workflow's platform matrix.

## Risks

Risks include runner image changes, deployment target incompatibilities, accidental Homebrew library linkage, architecture filtering mistakes, and duplicate YAML keys introduced during template edits.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
