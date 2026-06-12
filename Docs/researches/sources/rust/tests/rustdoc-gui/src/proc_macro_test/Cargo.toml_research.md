# Research: sources/rust/tests/rustdoc-gui/src/proc_macro_test/Cargo.toml

## Purpose
- Defines the Cargo package metadata for the `proc_macro_test` rustdoc GUI fixture.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-gui/src/proc_macro_test/Cargo.toml`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 8 source lines.

## Important APIs/Data Structures
- section `[package]`
- `package.name` = "proc_macro_test"
- `package.version` = "0.1.0"
- `package.edition` = "2021"
- section `[lib]`
- `lib.path` = "lib.rs"
- `lib.proc-macro` = true

## Control Flow
- Cargo reads package sections, then rustdoc GUI tooling builds the crate according to the manifest fields.

## Dependencies
- section `[package]`
- `package.name` = "proc_macro_test"
- `package.version` = "0.1.0"
- `package.edition` = "2021"
- section `[lib]`
- `lib.path` = "lib.rs"
- `lib.proc-macro` = true

## Integration Points
- Integrated as part of the rustdoc GUI fixture rooted at `sources/rust/tests/rustdoc-gui/src/proc_macro_test` or its Cargo package.
- Consumed by Cargo before rustdoc emits pages used by browser-driven GUI assertions.
- path category `rustdoc-gui`
- path category `src`

## Risks
- GUI fixtures depend on generated rustdoc structure and can be affected by theme, search, sidebar, or browser-rendering changes.

## Test/Build Signals
- build signal is successful Cargo metadata parsing and rustdoc generation for the fixture crate
