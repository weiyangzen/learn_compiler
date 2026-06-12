# Research: sources/rust/compiler/rustc_target/src/spec/base/windows_uwp_gnu.rs

## Purpose
Defines Windows UWP GNU target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It starts from Windows GNU options, sets `cfg_abi: Uwp`, `vendor: uwp`, disables rdylib export limiting, replaces late link libs with UWP-specific libraries, and clears dynamic/static unwind late args.

## Control Flow
Builds UWP MinGW late link args for direct and cc-wrapped GNU linkers, creates empty dynamic/static late arg maps, then returns a struct update over Windows GNU base.

## Dependencies
Uses Windows GNU base, linker flavor, ABI enum, link args, target options, and `add_link_args`.

## Integration Points
Concrete UWP GNU targets inherit app-container-compatible Windows GNU linking.

## Risks
The file contains a FIXME noting exception machinery/link inheritance is incomplete. Clearing unwind args changes behavior from the standard Windows GNU base.

## Test/Build Signals
UWP GNU link tests, Windows Store library availability checks, unwind behavior checks, and rdylib export tests are relevant.
