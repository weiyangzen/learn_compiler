# Research: sources/rust/src/tools/clippy/tests/ui-toml/large_include_file/too_big.txt

## Purpose
This text fixture supplies file content for the `large include file` Clippy UI-TOML test.

## Important APIs/Data Structures
- `Fixture payload size is 654 bytes.`
- `The file content is consumed through Rust include/file APIs rather than exposing Rust symbols.`

## Control Flow
- `Control flow is external: the paired Rust test reads or includes this payload so Clippy can evaluate configured size/path behavior.`

## Dependencies
- `Sibling Rust UI fixture`
- `Filesystem access from compiletest`

## Integration Points
- `Integrated by relative path from the Rust source in the same fixture directory.`

## Risks
- `Changing file size or content can flip threshold-sensitive diagnostics.`
- `Deleting or renaming the file will break include/path references in the Rust fixture.`

## Test/Build Signals
- `Run the associated Clippy UI-TOML fixture and verify expected diagnostics remain aligned.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/large_include_file/too_big.txt`
- `extension: .txt`
- `line_count: 1`
- `byte_count: 654`
- `size_bytes: 654`
