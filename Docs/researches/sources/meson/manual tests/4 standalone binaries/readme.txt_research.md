# Research: sources/meson/manual tests/4 standalone binaries/readme.txt

## Purpose
Documentation for the standalone binary manual test, explaining how the fixture demonstrates redistributable packages on Linux, macOS, and Windows.

## Important APIs/Data Structures
Important content identifies the platform-specific package forms: Linux archive with bundled dependencies, macOS app bundle/dmg, and Windows `.exe` installer, plus the expectation that each platform uses its corresponding build script.

## Control Flow
There is no executable control flow; it guides a developer to run the appropriate `build_ARCH` script and choose an old-enough Linux distribution for compatibility.

## Dependencies
Depends on the sibling package scripts and Meson build definition in the same manual test directory.

## Integration Points
Integrates human instructions with the fixture source, install scripts, and platform package builders.

## Risks
Risks are stale package names, dependency assumptions, and instructions that refer to old distribution strategy or tooling.

## Test/Build Signals
Signals are developer ability to follow the instructions and obtain the expected redistributable artifact on each platform.
