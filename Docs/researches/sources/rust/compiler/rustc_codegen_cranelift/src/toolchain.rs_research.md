# Research: sources/rust/compiler/rustc_codegen_cranelift/src/toolchain.rs

## Purpose
This file infers paths to target toolchain binaries from rustc's selected linker path.

## Important APIs/Data Structures
`get_toolchain_binary(sess, tool)` returns a `PathBuf` for a requested tool name. It uses `rustc_codegen_ssa::back::link::linker_and_flavor` to get the linker path.

## Control Flow
The function reads the linker filename. For `ld.lld`, it keeps `ld` as-is and substitutes other tools directly. Otherwise it rewrites common linker/compiler names by replacing `ld`, `gcc`, `clang`, or `cc` with the requested tool.

## Dependencies
It depends on rustc session/linker selection and standard `PathBuf` manipulation.

## Integration Points
Other backend paths can call this when they need a target-side tool near the configured linker, such as an assembler, archiver, or object utility.

## Risks
The replacement strategy is heuristic and can produce surprising names if a path contains one of the replacement substrings in an unexpected way. It assumes the linker filename is valid UTF-8.

## Test/Build Signals
Cross-compilation tests using custom linkers are the main signal. Failures would show as missing external tools or incorrect inferred binary names.
