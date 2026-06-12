# Research: sources/meson/test cases/rust/22 cargo subproject/subprojects/foo-0-rs/Cargo.toml

## Purpose
This TOML file belongs to the `22 cargo subproject/subprojects/foo-0-rs` fixture in the `rust` Meson test family. It models Cargo package, workspace, or dependency metadata that Meson's Rust/Cargo integration must translate into Meson targets and dependency objects.

## Important APIs/Data Structures
TOML sections are `package`, `lib`, `dependencies.notfound`, `dependencies`, `dependencies.common`, `dependencies.libname`, `target."cfg(unix)".dependencies.unixdep`, `features`; keys are `name`, `version`, `edition`, `crate-type`, `path`, `optional`, `mybar`, `features`, `default`, `f1`, `f2`, `f3`, `f4`. Important data structures are Cargo package tables, dependency tables, workspace membership, target metadata, and version constraints.

## Control Flow
TOML is declarative. Meson's Cargo interpreter reads package/workspace metadata, resolves dependency tables, and creates corresponding Meson subprojects or Rust targets before compilation.

## Dependencies
Dependency-related TOML entries include `package`, `lib`, `dependencies.notfound`, `dependencies`, `dependencies.common`, `dependencies.libname`, `target."cfg(unix)".dependencies.unixdep`. The file depends on neighboring Cargo source files and Meson wrappers in the same fixture directory.

## Integration Points
Integration points include Meson's Cargo-subproject loader, generated Meson build definitions, Rust crate naming, and any C consumers that link the generated Cargo-derived targets.

## Risks
Risks include version translation mismatches, workspace-member path handling, duplicate crate names, and differences between Cargo's dependency semantics and Meson's generated build graph.

## Test/Build Signals
Signals are successful Meson configuration of the Cargo package or workspace, compilation of translated Rust targets, and successful execution of any fixture tests that consume the resulting crate.
