# Research: sources/rust/library/portable-simd/.github/workflows/doc.yml

## Purpose
This workflow builds and deploys portable-simd documentation from the `master` branch to GitHub Pages.

## Important APIs/Data Structures
The workflow is named `Documentation`, triggers on pushes to `master`, and has a single `release` job. The job checks out the repository, updates and selects nightly Rust, runs `cargo doc --no-deps`, and deploys `./target/doc` to the `gh-pages` branch using `peaceiris/actions-gh-pages@v3`.

## Control Flow
On a master push, the Ubuntu runner checks out sources, installs nightly as the default toolchain, builds docs without dependencies, then publishes the generated documentation directory using the repository `GITHUB_TOKEN`.

## Dependencies
The workflow depends on GitHub Actions, Rustup nightly, Cargo/rustdoc, and the third-party `peaceiris/actions-gh-pages` action.

## Integration Points
It integrates with the same workspace described by `Cargo.toml`, publishes the public documentation surface for portable-simd, and depends on rustdoc accepting the crate's unstable features and documentation attributes.

## Risks
Nightly rustdoc changes can break documentation generation. Deployment depends on branch permissions and `GITHUB_TOKEN` behavior. Because it runs only on master pushes, pull requests rely on `ci.yml` doc-generation checks instead.

## Test/Build Signals
The build signal is `cargo doc --no-deps` succeeding on nightly. The deployment signal is a successful publication to the `gh-pages` branch with `target/doc` content.
