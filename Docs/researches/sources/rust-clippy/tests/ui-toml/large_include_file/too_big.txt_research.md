# Research: sources/rust-clippy/tests/ui-toml/large_include_file/too_big.txt

## Purpose
Fixture data file for a Clippy UI-TOML test, used by a Rust source file through include-style macros to exercise size-sensitive lint behavior.

## Important APIs/Data Structures
The file exposes raw byte content rather than Rust APIs. Its important properties are byte length (654 bytes), line count (1 lines), and representative content: `Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Maecenas accumsa`.

## Control Flow
There is no executable control flow. The test harness observes this file only when the paired Rust fixture includes it during compilation.

## Dependencies
Depends on the paired Rust test in the same directory and on the compiler include macro preserving file size and span metadata.

## Integration Points
Integrated by relative path from the Rust fixture under the same UI-TOML directory. It feeds the `large_include_file` configuration threshold rather than being compiled independently.

## Risks
Changing size, encoding, or file name can flip threshold-sensitive diagnostics or break include paths. Empty and oversized fixtures must stay distinct.

## Test/Build Signals
Build signal is successful discovery from the including Rust file and stable diagnostics from the Clippy UI-TOML harness. Source size is 654 bytes across 1 lines.
