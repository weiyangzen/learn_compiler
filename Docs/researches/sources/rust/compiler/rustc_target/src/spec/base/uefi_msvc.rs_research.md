# Research: sources/rust/compiler/rustc_target/src/spec/base/uefi_msvc.rs

## Purpose
Defines base target options for native UEFI systems using MSVC/COFF ABI conventions.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It layers on `base::msvc::opts()`, adds `/entry:efi_main` and `/subsystem:efi_application`, sets `os: Uefi`, LLD-backed MSVC linker flavor, disabled redzone, `.efi` suffix, abort panics, call-based stack probes, single-thread mode, `rust-lld`, and `entry_name: efi_main`.

## Control Flow
The function mutates the MSVC base with UEFI-specific pre-link args, then returns a struct update overriding UEFI runtime fields.

## Dependencies
Uses MSVC base options, linker flavor, OS, panic strategy, stack probe type, and target options.

## Integration Points
Concrete UEFI targets inherit this base for PE/COFF output and firmware entry/subsystem metadata.

## Risks
UEFI is single-threaded/static and follows Windows ABI conventions; redzone, entry point, subsystem, and stack-probe choices are required for firmware compatibility.

## Test/Build Signals
UEFI `.efi` link smoke tests, PE subsystem/entry inspection, stack probe codegen checks, and panic-abort builds are relevant.
