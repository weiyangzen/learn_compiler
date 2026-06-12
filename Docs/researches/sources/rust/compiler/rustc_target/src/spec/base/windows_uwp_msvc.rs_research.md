# Research: sources/rust/compiler/rustc_target/src/spec/base/windows_uwp_msvc.rs

## Purpose
Defines Windows UWP MSVC target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`, setting `cfg_abi: Uwp`, `vendor: uwp`, and adding MSVC pre-link args `/APPCONTAINER` and `mincore.lib` over Windows MSVC defaults.

## Control Flow
Creates a Windows MSVC-derived options value, mutates its pre-link args, and returns it.

## Dependencies
Uses Windows MSVC base, ABI enum, linker flavor, LLD enum, and target options.

## Integration Points
Concrete UWP MSVC targets use this for app-container linking and UWP import libraries.

## Risks
Pre-link args are required for UWP app-container compatibility. Missing `mincore.lib` can surface as unresolved platform symbols.

## Test/Build Signals
UWP MSVC link tests, app-container metadata checks, and runtime library resolution tests are relevant.
