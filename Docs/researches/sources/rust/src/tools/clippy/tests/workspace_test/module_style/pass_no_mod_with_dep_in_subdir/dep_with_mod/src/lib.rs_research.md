# Research: sources/rust/src/tools/clippy/tests/workspace_test/module_style/pass_no_mod_with_dep_in_subdir/dep_with_mod/src/lib.rs

## Purpose
Library root for a small workspace/path dependency fixture used by Clippy integration tests. The source currently has 7 lines and 158 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Exports modules and a simple `foo` function or lint-triggering helper depending on the crate. Named items: function `foo`, module `with_mod`.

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
