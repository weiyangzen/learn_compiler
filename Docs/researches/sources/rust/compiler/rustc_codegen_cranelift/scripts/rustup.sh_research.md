# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/rustup.sh

## Purpose

`rustup.sh` automates moving cg_clif to a new nightly and syncing the subtree with the rust-lang/rust repository.

## Important APIs/Data Structures

Important commands are `prepare`, `commit`, `push`, and `pull`; helper `check_git_fixed_subtree`; variables `TOOLCHAIN`, `cg_clif`, branch names, and downloaded nightly commit hashes.

## Control Flow

`prepare` installs a nightly, rewrites `rust-toolchain.toml`, removes old nightlies, cleans, and prepares downloads. `commit` commits the toolchain bump. `push` and `pull` use a fixed git-subtree script to exchange the cg_clif subtree with a sibling rust checkout and merge sync branches.

## Dependencies

Dependencies include bash, rustup, git, `git-fixed-subtree.sh`, curl for nightly commit hashes, a sibling `../rust` checkout, and local remotes/branches such as `my` and `sync_from_rust`.

## Integration Points

It integrates release/toolchain maintenance with `rust-toolchain.toml`, `clean_all.sh`, `y.sh prepare`, and rust subtree synchronization.

## Risks

Risks include destructive nightly uninstall loops, brittle branch/remote assumptions, merge conflicts, network failures, and rewriting the pinned toolchain without corresponding source fixes.

## Test/Build Signals

Signals are updated `rust-toolchain.toml`, successful `./y.sh prepare`, a commit message containing `Rustup to`, and successful subtree sync branches/merges.
