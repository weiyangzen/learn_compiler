# Research: sources/ninja/src/msvc_helper_test.cc

## Purpose
Tests Windows MSVC helper path escaping and subprocess wrapper behavior.

## Important APIs/Data Structures
- `EscapeForDepfile`.
- `CLWrapper::SetEnvBlock` and `CLWrapper::Run`.
- GoogleTest assertions compare captured stdout exactly.

## Control Flow
The first test checks that spaces in a Windows-style path are escaped for depfiles. The env-block test runs `cmd` with a custom variable block. The stderr test verifies that wrapper output collection excludes stderr.

## Dependencies
Depends on `msvc_helper.h`, `test.h`, and `util.h`; runtime tests require Windows `cmd`.

## Integration Points
Protects `msvc_helper-win32.cc` and the `ninja -t msvc` command path.

## Risks
Tests are Windows-environment dependent and use shell commands. They do not exercise include parsing or depfile writing from `msvc_helper_main-win32.cc`.

## Test/Build Signals
Passing tests signal correct depfile escaping, environment block propagation, and stdout-only capture.
