# Research: sources/rust/library/stdarch/.github/workflows/rustc-pull.yml

## Purpose
This workflow schedules and exposes manual subtree syncs from rustc using the shared `josh-sync` automation.

## Important APIs/Data Structures
- Workflow triggers: `workflow_dispatch` and a cron schedule at 04:00 UTC every Monday and Thursday.
- Single job: `pull`.
- Reusable workflow: `rust-lang/josh-sync/.github/workflows/rustc-pull.yml@main`.
- Inputs: GitHub app ID, PR author, Zulip stream/bot email, base branch, and sync branch name.

## Control Flow
The `pull` job runs only in the canonical `rust-lang/stdarch` repository. When triggered, it delegates all sync behavior to the reusable `josh-sync` workflow with repository-specific metadata and secrets.

## Dependencies
It depends on GitHub Actions reusable workflow support, the `rust-lang/josh-sync` repository, configured repository variables, GitHub app private key secret, and Zulip API token secret.

## Integration Points
This is a repository maintenance integration rather than a code build path. It coordinates stdarch changes with rustc subtree sync automation and publishes status or discussion through Zulip.

## Risks
Because the job is conditional on repository identity, forks will not execute it. Broken app credentials, missing Zulip secrets, or upstream reusable workflow changes can block automated pulls. The schedule means failures might remain unnoticed until the next sync window or manual dispatch.

## Test/Build Signals
There is no direct Rust build signal. The observable signal is whether the reusable sync workflow completes and opens or updates the `rustc-pull` branch/PR as expected.
