# Research: sources/rust/compiler/rustc_target/src/spec/base/windows_gnu.rs

## Purpose
Defines common Windows GNU/MinGW target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It defines ASLR/image-base pre-link args, MinGW runtime library order, dynamic/static unwind library sets, MinGW self-contained CRT objects, Windows COFF metadata, DWARF debuginfo, and `_mcount`.

## Control Flow
Builds linker argument maps for GNU direct and cc-wrapped linkers, including separate late args for dynamic and static unwind modes, then returns a target options literal.

## Dependencies
Uses `Cow`, binary/debug/split-debug/env/OS/linker enums, link self-contained defaults, CRT object helpers, `add_link_args`, and `cvs!`.

## Integration Points
Concrete Windows GNU targets inherit MinGW startup/runtime behavior and self-contained CRT inference.

## Risks
Library ordering was found empirically and is fragile. Static unwind libraries can break unwinding across DLL/FFI boundaries, while dynamic unwind adds DLL dependencies.

## Test/Build Signals
MinGW link tests, DLL/exe smoke tests, unwind across DLL tests, self-contained CRT tests, and DWARF split-debug restrictions are relevant.
