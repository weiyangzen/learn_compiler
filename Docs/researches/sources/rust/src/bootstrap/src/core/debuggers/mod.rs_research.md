# Research: sources/rust/src/bootstrap/src/core/debuggers/mod.rs

## Purpose
This file groups debugger discovery helpers for bootstrap and re-exports the debugger-specific APIs used by debuginfo test setup.

## Important APIs/Data Structures
- Re-exports `Cdb` and `discover_cdb` from `cdb.rs`.
- Re-exports `Gdb` and `discover_gdb` from `gdb.rs`.
- Re-exports `Lldb` and `discover_lldb` from `lldb.rs`.
- Declares private submodules `cdb`, `gdb`, and `lldb`.

## Control Flow
There is no runtime logic in this file. It is a module facade.

## Dependencies
The file depends only on its sibling debugger modules.

## Integration Points
Other bootstrap modules import debugger discovery through this module rather than reaching into individual files. This keeps CDB, GDB, and LLDB discovery behind one namespace.

## Risks
Changing re-export visibility can break compiletest integration. Adding a new debugger should follow this module's facade pattern.

## Test/Build Signals
Compilation is the main signal for this facade. Debugger behavior is validated through the individual discovery functions and debuginfo test runs.
