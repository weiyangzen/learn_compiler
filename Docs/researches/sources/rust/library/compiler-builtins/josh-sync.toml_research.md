# Research: sources/rust/library/compiler-builtins/josh-sync.toml

## Purpose

This configuration identifies the upstream repository and path used for syncing the compiler-builtins subtree.

## Important APIs/Data Structures

The data keys are `org = "rust-lang"`, `repo = "compiler-builtins"`, and `path = "library/compiler-builtins"`.

## Control Flow

Sync tooling reads the TOML values to map this directory to the corresponding upstream repository location.

## Dependencies

Dependencies are the external Josh sync tooling and the rust-lang/compiler-builtins repository layout.

## Integration Points

It integrates repository maintenance between the Rust tree and the compiler-builtins upstream project.

## Risks

Incorrect org, repo, or path values can sync from or to the wrong location.

## Test/Build Signals

The signal is successful subtree synchronization; there is no Rust build signal for this config alone.
