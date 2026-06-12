# Research: sources/rust/src/tools/run-make-support/src/external_deps/c_cxx_compiler/extras.rs

## Purpose
This module computes extra native compiler/linker flags needed by run-make tests across platforms.

## Important APIs/Data Structures
Public APIs include `extra_c_flags`, `extra_cxx_flags`, and `extra_linker_flags` as re-exported by the parent module. Helper `get_windows_msvc_libs` builds the MSVC library list.

## Control Flow
The code branches on target predicates and host `uname`. Windows MSVC returns `.lib` dependencies plus optional `/arm64EC`; Windows GNU returns `-l...` forms; Hexagon gets unwind/builtins flags; Unix-like hosts get platform-specific system libraries.

## Dependencies
It depends on target helpers `is_arm64ec`, `is_win7`, `is_windows`, `is_windows_msvc`, `target`, and `uname`.

## Integration Points
The flags support C/C++ and Rust link tests that need platform system libraries or C++ runtime libraries.

## Risks
String-based OS detection can become stale as targets evolve. Link flag choices encode platform assumptions that may differ for cross-linking toolchains.

## Test/Build Signals
Signals are successful native linking in run-make tests on the relevant platforms. Missing libraries surface as linker failures.
