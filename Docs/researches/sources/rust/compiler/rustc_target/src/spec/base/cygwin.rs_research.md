# Research: sources/rust/compiler/rustc_target/src/spec/base/cygwin.rs

## Purpose
Defines common target options for Cygwin.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It builds pre-link args for image base/dynamicbase behavior, late link libraries for Cygwin/GCC/Windows system libs, and sets COFF, Windows-like, Unix-family, DWARF, emulated TLS, and `.dll`/`.exe` naming behavior.

## Control Flow
`opts` builds linker argument maps for GNU linker invocations with and without `cc`, then returns a populated `TargetOptions` literal.

## Dependencies
Uses `TargetOptions::link_args`, `add_link_args`, linker flavor enums, OS/binary/debug/split-debug/TLS enums, and `cvs!`.

## Integration Points
Used by Cygwin concrete targets to interoperate with the Cygwin runtime and Windows COFF loader semantics.

## Risks
Library ordering is ABI/linker sensitive. Disabled function sections and emulated TLS are deliberate compatibility choices.

## Test/Build Signals
Cygwin link smoke tests, DLL/executable builds, TLS tests, and unwind-table/backtrace checks are useful.
