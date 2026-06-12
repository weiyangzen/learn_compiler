# Research: sources/rust/src/tools/rust-installer/src/generator.rs

## Purpose

Implements the `generate` subcommand that turns an installation image directory into a component installer package with manifests, install script, and compressed archives.

## Important APIs and Data Structures

The `actor!` macro defines `Generator` CLI fields. `Generator::run` orchestrates generation, and `copy_and_manifest` copies input files while producing `manifest.in` entries as `file:` or `dir:` directives. `BTreeSet` gives deterministic manifest ordering.

## Control Flow

`run` creates/cleans the package directory, copies the image into a component subdirectory, writes `components` and `rust-installer-version`, copies optional non-installed overlay files into the package root, generates `install.sh` through `Scripter`, and creates tarballs through `Tarballer`.

## Dependencies

Depends on `Scripter`, `Tarballer`, compression option types, filesystem utilities, `walkdir` through `copy_with_callback`, and `anyhow` for path validation failures.

## Integration Points

Integrated with `gen-installer.sh`, `test.sh`, and downstream combined installers. The manifest shape it emits is consumed by `install-template.sh` during install/uninstall.

## Risks

Risks include rejecting non-Unicode paths or path components containing backslashes, incorrect bulk-directory selection causing uninstall granularity changes, and accidental inclusion/exclusion through overlays or manifest rules.

## Test and Build Signals

Signals include basic install/uninstall tests, bulk directory tests, non-installed overlay tests, package-name tests, and compression-format tests in `test.sh`.
