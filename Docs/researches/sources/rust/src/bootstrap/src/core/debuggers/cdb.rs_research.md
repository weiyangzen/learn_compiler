# Research: sources/rust/src/bootstrap/src/core/debuggers/cdb.rs

## Purpose
This file discovers the Windows CDB debugger for MSVC debuginfo tests.

## Important APIs/Data Structures
- `Cdb` stores the resolved `cdb.exe` path.
- `discover_cdb` returns `Some(Cdb)` only on Windows when the target ends with `-pc-windows-msvc` and a matching Windows Kits debugger binary exists.

## Control Flow
Discovery first rejects non-Windows builds and non-MSVC Windows targets. It then reads `ProgramFiles(x86)` or `ProgramFiles`, maps the current host architecture to a Windows debugger directory (`x86`, `x64`, `arm64`, or `arm`), constructs `Windows Kits\10\Debuggers\<arch>\cdb.exe`, and returns it if the path exists.

## Dependencies
The file depends on `std::env`, `PathBuf`, and `TargetSelection` helpers.

## Integration Points
`debuggers/mod.rs` re-exports `Cdb` and `discover_cdb`. Compiletest debuginfo setup can use the discovered CDB path when running MSVC debugger tests.

## Risks
The discovery path is Windows SDK specific and intentionally narrow; older SDKs or nonstandard installations are not searched. Host architecture, not target architecture, selects the debugger directory. The file comment notes the discovery logic is questionable legacy behavior.

## Test/Build Signals
There are no direct tests in the listed files. Practical validation is running MSVC debuginfo tests on Windows with the Windows 10 SDK installed.
