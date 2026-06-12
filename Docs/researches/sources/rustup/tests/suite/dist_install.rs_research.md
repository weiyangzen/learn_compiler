# Research: sources/rustup/tests/suite/dist_install.rs

## Purpose
This file tests the low-level mock distribution installer mechanics used by rustup's higher-level CLI tests. It verifies mock package layout, component discovery, installation, uninstallation, component metadata validation, and installing into a missing prefix.

## Important APIs/data structures
Key structures are `MockInstallerBuilder`, `MockComponentBuilder`, `MockFile`, `DistContext`, `DirectoryPackage`, `Components`, `Transaction`, and `InstallPrefix`. The tests inspect component manifests, use `DirectoryPackage::new` and `contains`, install named components into a prefix, and open installed component state through `Components::open`.

## Control flow
Tests build temporary mock installers, create a distribution context, start a transaction, install one or more components, commit, and assert filesystem state. Uninstall coverage iterates `components.list()`, invokes `component.uninstall(tx)`, commits, then asserts files and directories are removed.

## Dependencies
It depends on `tempfile`, `std::fs::File`, `std::io::Write`, rustup's distribution component/prefix modules, and rustup test builders.

## Integration points
The file bridges test fixture generation with actual installer package and transaction code. Higher-level CLI tests depend on these mocks behaving like real rust-installer packages.

## Risks
The `uninstall_best_effort` test is a placeholder, so best-effort uninstall behavior may lack direct coverage here. Tests assume exact metadata version error text and filesystem layout conventions.

## Test/build signals
Rust unit tests in this module pass when mock installers produce expected directories, package version validation rejects unsupported metadata, components install/uninstall transactionally, and nonexistent prefixes are created on install.
