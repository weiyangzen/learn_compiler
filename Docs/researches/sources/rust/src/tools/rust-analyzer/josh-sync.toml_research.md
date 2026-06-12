# Research: sources/rust/src/tools/rust-analyzer/josh-sync.toml

## Purpose
This file configures Josh-based synchronization for the rust-analyzer subtree inside the Rust repository. It records the source repo identity, the subtree filter, and a post-pull formatting action.

## Important APIs/Data Structures
- `repo = "rust-analyzer"` names the upstream repository.
- `filter` maps a specific revision prefix under `src/tools/rust-analyzer` to the subtree path `/src/tools/rust-analyzer`.
- `[[post-pull]]` declares a post-sync command.
- `cmd = ["cargo", "fmt"]` formats after pulling synchronized changes.
- `commit-message = "Format code"` supplies the post-pull formatting commit message.

## Control Flow
A Josh sync process reads the repository/filter configuration, projects the upstream rust-analyzer content into the Rust tree location, then executes post-pull hooks. The only listed hook runs `cargo fmt` and records formatting as a separate commit message when needed.

## Dependencies
This file depends on Josh sync tooling, Git history containing the referenced revision/filter, Cargo/rustfmt availability, and the Rust repository path layout that places rust-analyzer under `src/tools/rust-analyzer`.

## Integration Points
It integrates upstream rust-analyzer development with the Rust monorepo copy. The post-pull hook keeps synchronized code formatted according to Cargo/rustfmt rules used by this subtree.

## Risks
- The hard-coded revision/filter expression is central to sync correctness; mistakes can import the wrong subtree or lose files.
- Running `cargo fmt` after sync can create formatting-only changes that obscure upstream diffs if not separated cleanly.
- Tooling or path layout changes in Josh or the Rust repo can invalidate the filter.

## Test/Build Signals
Successful sync tooling should apply the filter, run `cargo fmt`, and leave the subtree buildable. Follow-up signals are Rust workspace formatting checks and package-level `cargo check`/`cargo test` for affected rust-analyzer crates.
