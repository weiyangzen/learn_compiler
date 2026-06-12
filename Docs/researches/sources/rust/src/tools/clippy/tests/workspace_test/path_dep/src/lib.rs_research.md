# Research: sources/rust/src/tools/clippy/tests/workspace_test/path_dep/src/lib.rs

## Purpose
Library root for a small workspace/path dependency fixture used by Clippy integration tests. The source currently has 6 lines and 104 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Exports modules and a simple `foo` function or lint-triggering helper depending on the crate. Named items: function `lint_me`.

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
