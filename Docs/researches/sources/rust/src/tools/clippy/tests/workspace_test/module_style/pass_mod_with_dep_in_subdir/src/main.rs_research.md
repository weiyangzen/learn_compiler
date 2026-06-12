# Research: sources/rust/src/tools/clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/main.rs

## Purpose
Binary root for a workspace fixture crate used by Clippy integration tests. The source currently has 13 lines and 265 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Defines `fn main()` and module declarations or crate-level lint attributes relevant to the fixture. Named items: function `main`, module `bad`, module `more`.

## Control Flow
Cargo/Clippy compiles the crate as part of a workspace fixture; the file mainly contributes module graph shape rather than runtime behavior.

## Dependencies
Depends on sibling fixture modules and any path dependency declared by the local Cargo manifest.

## Integration Points
Referenced by `tests/workspace.rs` through `cargo clippy` invocations over the fixture directories.

## Risks
Renaming or moving this file changes the exact module-layout lint scenario being tested.

## Test/Build Signals
The integration test passes when Clippy emits no unexpected diagnostics for the fixture layout.
