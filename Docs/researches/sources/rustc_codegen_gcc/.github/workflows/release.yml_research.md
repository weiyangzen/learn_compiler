# Research: sources/rustc_codegen_gcc/.github/workflows/release.yml

## Purpose

`sources/rustc_codegen_gcc/.github/workflows/release.yml` defines a GitHub Actions workflow for rustc_codegen_gcc build, CI, configuration, and helper tooling.

## Important APIs and Data Structures

- configuration key/record: `name: CI with sysroot compiled in release mode`
- configuration key/record: `on:`
- configuration key/record: `push:`
- configuration key/record: `branches:`
- configuration key/record: `pull_request:`
- configuration key/record: `permissions:`
- configuration key/record: `contents: read`
- configuration key/record: `env:`
- configuration key/record: `RUST_BACKTRACE: 1`
- configuration key/record: `LLVM_BIN_DIR: /usr/bin`

## Control Flow

- GitHub Actions reads triggers, jobs, matrices, steps, environment, and shell commands in order during CI.

## Dependencies

- GitHub Action `actions/checkout@v4`
- GitHub Action `Swatinem/rust-cache@v2`
- workflow shell command `rustup show`
- workflow shell command `sudo apt-get install ninja-build ripgrep llvm-14-tools llvm`
- workflow shell command `curl -LO https://github.com/rust-lang/gcc/releases/latest/download/gcc-15.deb`
- workflow shell command `|`
- workflow shell command `sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-14 30`
- workflow shell command `|`
- workflow shell command `|`
- workflow shell command `|`

## Integration Points

- Located at `sources/rustc_codegen_gcc/.github/workflows`, making it part of the repository automation/build surface for `rustc_codegen_gcc build, CI, configuration, and helper tooling`.
- Integrates through the file name and format conventions expected by Cargo, GitHub Actions, typos/cspell, rustfmt, triagebot, or bootstrap tooling.
- Changes here should be reviewed with the consuming command or CI workflow rather than as isolated text edits.

## Risks

- Configuration changes can silently alter CI coverage, dependency resolution, spelling allowances, or bootstrap behavior.
- Because this report is limited to the listed file, cross-file contracts must be validated by the owning tool rather than inferred here.

## Test and Build Signals

- Validate with the owning tool: Cargo for manifests/locks, GitHub Actions syntax for workflows, JSON/TOML parsers for config, or bootstrap invocation for `x` scripts.
- A useful low-cost signal is that the file parses successfully and preserves the key records listed above.
