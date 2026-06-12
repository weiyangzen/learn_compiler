# Research: sources/rust/src/bootstrap/src/core/debuggers/lldb.rs

## Purpose
This file discovers LLDB for debuginfo tests and captures its version output.

## Important APIs/Data Structures
- `Lldb` stores `lldb_exe` and `lldb_version`.
- `discover_lldb` chooses an explicitly configured LLDB path or falls back to `lldb`, then runs `--version`.

## Control Flow
Discovery selects `builder.config.lldb` if present, otherwise `PathBuf::from("lldb")`. It runs the command with `allow_failure`, reads stdout only on success, filters out empty version output, and returns `Some(Lldb)` when a nonempty version string is available.

## Dependencies
The file depends on `Builder`, `command`, and `PathBuf`.

## Integration Points
`debuggers/mod.rs` re-exports `Lldb` and `discover_lldb`. Debuginfo test orchestration can pass the path and version to compiletest.

## Risks
Ambient `PATH` discovery is explicitly called out by a FIXME as potentially too permissive. Version parsing is minimal; any nonempty stdout is accepted. Some LLDB builds may print version information to stderr, which would be ignored by this logic.

## Test/Build Signals
No direct tests are present in the listed files. Practical validation is successful `lldb --version` capture and passing LLDB debuginfo tests.
