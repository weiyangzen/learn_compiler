# Research: sources/rust/library/compiler-builtins/.github/workflows/rustc-pull.yml

## Purpose

This workflow schedules and exposes manual subtree synchronization from the Rust compiler tree into the standalone `compiler-builtins` repository using the shared `rust-lang/josh-sync` automation.

## Important APIs/Data Structures

The workflow has one reusable-workflow job, `pull`, gated to `github.repository == 'rust-lang/compiler-builtins'`. Inputs include GitHub App credentials, PR author, Zulip stream/topic/bot email, base branch `main`, and branch name `rustc-pull`.

## Control Flow

It runs on `workflow_dispatch` or every Monday and Thursday at 04:00 UTC. If the repository guard passes, it delegates to `rust-lang/josh-sync/.github/workflows/rustc-pull.yml` at a pinned revision. The reusable workflow performs the pull, branch/PR operations, and Zulip reporting.

## Dependencies

Dependencies are GitHub scheduled workflows, the pinned `rust-lang/josh-sync` reusable workflow, repository variables for the GitHub App ID, secrets for the app private key and Zulip token, and josh-sync configuration such as `josh-sync.toml`.

## Integration Points

This workflow connects the standalone `compiler-builtins` repository to the Rust monorepo subtree workflow. It also integrates with Zulip notifications for libs/compiler-builtins synchronization status and with GitHub PR automation through an app identity.

## Risks

The biggest risks are credential drift, upstream reusable workflow changes, subtree mapping mismatches, and automated PRs that pull incompatible rustc changes. The repository guard prevents forks from trying to use unavailable secrets.

## Test/Build Signals

A successful run creates or updates the `rustc-pull` synchronization branch/PR and reports through the configured channels. Follow-up validation comes from normal CI on the generated PR rather than from this lightweight delegating workflow itself.
