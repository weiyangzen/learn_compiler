# Research: sources/rust/compiler/rustc_target/src/spec/base/windows_msvc.rs

## Purpose
Defines common Windows MSVC target options by layering Windows-specific fields over the generic MSVC base.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Windows OS, MSVC env, `pc` vendor, dynamic linking, Windows suffix/prefix conventions, Windows family, CRT static dylib allowance/respect, unwind table requirement, default libraries enabled, and TLS enabled.

## Control Flow
Creates `base::msvc::opts()` and returns a struct update overriding Windows-specific fields.

## Dependencies
Uses MSVC base, OS/env, target options, and `cvs!`.

## Integration Points
Concrete Windows MSVC targets inherit this for Visual C++ runtime and COFF/PDB behavior.

## Risks
Keeping `no_default_libraries: false` is important because MSVC object files encode linker directives for CRT dependencies. Changing it can require manual runtime library specification.

## Test/Build Signals
Windows MSVC link tests, CRT static/dynamic mode tests, TLS tests, and PDB/debug-info checks are relevant.
