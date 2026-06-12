# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/linker/tests.rs

## Purpose
`linker/tests.rs` contains focused unit tests for argument forwarding from rustc's linker abstraction to C compiler driver command lines. It protects the behavior of `convert_link_args_to_cc_args()` in `linker.rs`.

## Important APIs/Data Structures
- `Command::new("foo")` creates a test command without invoking an actual linker.
- `convert_link_args_to_cc_args()` transforms raw linker arguments into either grouped `-Wl,...` arguments or repeated `-Xlinker <arg>` pairs.
- `Command::get_args()` exposes the accumulated argument list for exact comparison.

## Control Flow
`test_rpaths_to_args()` passes `-rpath path1 -rpath path2` and expects a single grouped `-Wl,-rpath,path1,-rpath,path2` argument. `test_xlinker()` passes a mixed sequence where some arguments contain commas. The conversion groups comma-free runs into `-Wl` arguments, flushes the group before comma-containing values, and emits those values through `-Xlinker` so their commas are not interpreted as `-Wl` separators.

## Dependencies
- Imports all relevant items from the parent `linker.rs` module via `use super::*`.
- Depends on the local `Command` abstraction and `OsStr` argument comparisons.
- Runs only as part of the Rust unit-test build for the module.

## Integration Points
- Directly guards `GccLinker` and other C-compiler-driver cases where `link_args()` wraps underlying linker arguments.
- Supports rpath generation and any higher-level link code that passes linker-native flags through a C compiler.
- Prevents regressions in comma escaping, which affects flags such as version scripts, rpaths, linker plugins, or target-specific options when routed through `cc`.

## Risks
- The tests only cover argument serialization, not actual linker execution.
- They do not validate non-UTF-8 arguments or platform-specific command parsing.
- A future change to `Command::get_args()` ordering or representation could require updates even if emitted process arguments remain equivalent.

## Test/Build Signals
- Passing `test_rpaths_to_args` signals that simple rpath flags are compactly grouped.
- Passing `test_xlinker` signals that comma-containing linker arguments are protected with `-Xlinker`.
- Broader build signal is successful `rustc_codegen_ssa` unit-test execution; these tests do not require target toolchains.
