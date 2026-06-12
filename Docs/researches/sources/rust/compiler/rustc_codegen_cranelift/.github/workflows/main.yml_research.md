# Research: sources/rust/compiler/rustc_codegen_cranelift/.github/workflows/main.yml

## Purpose
This is the primary GitHub Actions CI workflow for `rustc_codegen_cranelift`. It checks todos and formatting, builds and tests cg_clif across multiple targets, verifies tests under LLVM, runs benchmarks, builds distribution artifacts, and publishes a rolling development release on `main`.

## Important APIs/data structures
The workflow is named `CI`, triggers on `push` and `pull_request`, sets Bash as the default shell, disables incremental compilation, and uses `RUSTFLAGS=-Dwarnings`. Jobs include `todo_check`, `rustfmt`, `test`, `test_llvm`, `bench`, `dist`, and `release`.

## Control flow
Early jobs check todos and formatting. The main `test` matrix covers Linux, ARM Linux, macOS Intel and ARM, s390x and riscv64 cross/emulated Linux, and Windows MSVC/GNU. Each job caches `build/cg_clif`, prepares dependencies, builds without a sysroot, runs tests, installs an LLVM target, and reruns tests with an LLVM sysroot. Separate jobs test the suite under LLVM, benchmark with hyperfine, build distributable sysroots, upload artifacts, and on `main` assemble those artifacts into a prerelease named `dev`.

## Dependencies
It depends on GitHub Actions checkout/cache/upload/download actions, rustup, apt packages for cross toolchains and hyperfine, `cargo fmt`, `rustfmt`, `y.sh`, `scripts/*.rs`, and GitHub CLI release commands.

## Integration points
This workflow is the central gate for cg_clif changes. It coordinates with build-system scripts, target-specific config, artifact distribution, and GitHub Releases. The release job depends on `todo_check`, `rustfmt`, `test`, and `dist`.

## Risks
The broad matrix is sensitive to runner image changes, cross-toolchain package availability, rustup target availability, and cache key correctness. `RUSTFLAGS=-Dwarnings` can make subtree syncs fail on new warnings. The release job deletes and recreates the `dev` release, so artifact naming and complete downloads matter.

## Test/build signals
Passing CI indicates formatting compliance, no stale todos, successful cg_clif builds and tests across enabled targets, successful LLVM-backend test compatibility, benchmark build viability, packaged artifacts for all distribution targets, and successful release assembly on `main`.
