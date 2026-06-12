# Research: sources/ninja/src/msvc_helper.h

## Purpose
Declares the deprecated MSVC helper interface used by Ninja's Windows `-t msvc` subtool.

## Important APIs/Data Structures
- `EscapeForDepfile` formats paths for depfile output.
- `CLWrapper` stores an optional Windows environment block and exposes synchronous `Run`.

## Control Flow
The header-level contract is simple: optionally call `SetEnvBlock`, then `Run(command, output)` to execute and collect raw stdout while receiving an integer exit code.

## Dependencies
Includes `<string>` and leaves the environment block as `void*` to avoid Windows headers in the public declaration.

## Integration Points
Implemented by `msvc_helper-win32.cc`, used by `msvc_helper_main-win32.cc`, and tested by `msvc_helper_test.cc`.

## Risks
The API is Windows-specific despite the generic header. Environment block lifetime remains with the caller and must outlive `Run`.

## Test/Build Signals
Windows-only helper tests and compilation of the `msvc` tool validate the declaration.
