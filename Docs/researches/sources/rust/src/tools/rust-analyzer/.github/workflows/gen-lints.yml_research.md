# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/gen-lints.yml

## Purpose
This workflow periodically regenerates lint and feature-flag data and submits a pull request.

## Important APIs/Data Structures
The `lints-gen` job has pull-request write permission, uses a GitHub App token, runs `cargo codegen lint-definitions`, and creates a PR through `peter-evans/create-pull-request`.

## Control Flow
On weekly schedule or manual dispatch, it checks out the repo, defaults to nightly Rust, runs codegen, creates an app token from repository variables/secrets, and opens or updates branch `ci/gen-lints` with a signed commit and label `A-infra`.

## Dependencies
It depends on nightly Rust, cargo codegen support, GitHub App credentials, and the create-pull-request action.

## Integration Points
It keeps generated lint definitions in sync with upstream compiler state.

## Risks
Bad generated output can be automatically proposed. Missing app credentials prevent PR creation. The workflow assumes codegen output path and PR body stay accurate.

## Test/Build Signals
Signals are successful codegen and creation/update of a PR titled `Update generated lints`.
