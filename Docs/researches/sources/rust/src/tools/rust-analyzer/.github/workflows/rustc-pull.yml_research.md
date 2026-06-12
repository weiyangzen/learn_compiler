# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/rustc-pull.yml

## Purpose
This workflow periodically imports rustc-side changes into rust-analyzer through the josh-sync automation.

## Important APIs/Data Structures
It defines a `pull` reusable-workflow job using `rust-lang/josh-sync/.github/workflows/rustc-pull.yml@main` with GitHub App and Zulip configuration inputs.

## Control Flow
On manual dispatch or Monday/Thursday schedule, the job calls the reusable workflow with bot author, stream id, base branch, branch name `rustc-pull`, and required secrets.

## Dependencies
It depends on the external `rust-lang/josh-sync` workflow, GitHub App credentials, and Zulip bot credentials.

## Integration Points
It opens synchronization PRs against rust-analyzer master and posts status to Zulip.

## Risks
The behavior is delegated to an external workflow pinned to `main`, so changes there affect this workflow. Missing secrets or app variables block synchronization.

## Test/Build Signals
Signals are successful reusable workflow completion and creation/update of rustc-pull PRs.
