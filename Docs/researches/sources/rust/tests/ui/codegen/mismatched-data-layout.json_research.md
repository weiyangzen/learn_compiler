# Research: sources/rust/tests/ui/codegen/mismatched-data-layout.json

## Purpose
This JSON fixture supports rustc code generation and backend regression behavior. Its filename indicates mismatched data layout, and the content provides a non-Rust input consumed by the neighboring UI test rather than a standalone crate.

## Important APIs/Data Structures
The important data structure is the JSON object with keys `llvm-target`, `data-layout`, `arch`, `target-endian`, `target-pointer-width`, `os`, `linker-flavor`, `linker`, `executables`. It is used as target metadata or auxiliary compiler input, so its field spelling and value types are the API surface.

## Control Flow
There is no executable control flow in this fixture. The compiletest-driven Rust source that references it causes rustc to load the JSON, validate the fields, and then report or continue based on the configured target data.

## Dependencies
The fixture depends on the adjacent UI test and rustc's JSON target-spec parser. It has no imports or Rust-level declarations of its own.

## Integration Points
It integrates with compiletest through its neighboring source file and with rustc target configuration loading. Any change to the JSON schema, target field defaults, or validation diagnostics can alter the expected test result.

## Risks
The risk is schema drift: a key rename, default change, or stricter target validation can make this fixture fail before the intended codegen behavior is reached. Because it is data-only, diagnostics usually point at parser or configuration boundaries rather than ordinary Rust spans.

## Test/Build Signals
The build signal is whether the UI test that names this JSON reaches the expected diagnostic or codegen path. Successful parsing of keys `llvm-target`, `data-layout`, `arch`, `target-endian`, `target-pointer-width`, `os`, `linker-flavor`, `linker`, plus 1 more is the first prerequisite.
