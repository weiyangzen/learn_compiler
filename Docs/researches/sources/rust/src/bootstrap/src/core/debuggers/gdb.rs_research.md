# Research: sources/rust/src/bootstrap/src/core/debuggers/gdb.rs

## Purpose
This file discovers GDB for debuginfo tests, honoring explicit bootstrap config and Android cross-toolchain paths.

## Important APIs/Data Structures
- `Gdb<'a>` stores the selected GDB path as `Cow<'a, Path>`, allowing either a borrowed configured path or an owned computed Android path.
- `discover_gdb` takes a `Builder` and optional Android metadata and returns a working debugger if `gdb --version` succeeds.

## Control Flow
If `builder.config.gdb` is explicitly set, discovery returns that path without probing. Otherwise it selects `<android_cross_path>/bin/gdb` for Android or plain `gdb` from `PATH` for normal hosts. It runs `--version` through `BootstrapCommand::allow_failure` and returns `Some` only on success.

## Dependencies
The file depends on `android::Android`, `Builder`, `BootstrapCommand`, `Cow`, and `Path`.

## Integration Points
`debuggers/mod.rs` re-exports `Gdb` and `discover_gdb`. `sanity.rs` may populate `config.gdb` from configured path or `PATH`, and debuginfo test setup can use the discovered value.

## Risks
Explicitly configured GDB is trusted even if it is empty or invalid, as noted by the FIXME. Ambient `PATH` discovery may pick up an unexpected debugger. Android path construction assumes a `bin/gdb` layout.

## Test/Build Signals
No direct tests are present in the listed files. Runtime signal is whether `gdb --version` succeeds and debuginfo tests can execute.
