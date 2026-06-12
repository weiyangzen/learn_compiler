# Research: sources/rust/tests/ui/resolve/no-implicit-prelude-nested.rs

## Purpose
This negative UI test covers Rust name resolution for `no implicit prelude nested`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Test`, fn `foo`, fn `qux`, fn `main`. Main semantic features: array repeat expressions, name resolution and imports. The source is small and purpose-built: 54 physical lines, 46 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 18 inline diagnostic marker lines. Representative code fragments: `#[no_implicit_prelude]`; `mod foo {`; `mod baz {`; `struct Test;`; `impl Add for Test {}`; `impl Clone for Test {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`, `mod baz {`, `mod qux_inner {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/no-implicit-prelude-nested.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 6 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #[no_implicit_prelude]. Expected diagnostics include: `ERROR cannot find trait Add in this scope`; `ERROR expected trait, found derive macro Clone`; `ERROR cannot find trait Iterator in this scope`; `ERROR cannot find trait ToString in this scope`; `ERROR cannot find trait Writer in this scope`; `ERROR cannot find function drop in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
