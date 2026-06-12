# Research: sources/yasm/Mkfiles/vc10/readme.vc10.txt

## Purpose
This document explains how to build and use Yasm with Microsoft Visual Studio 2010 and its VC10 toolchain.

## Important APIs/Data Structures
Important procedural elements are requirements for 64-bit tools/Windows SDK, opening `Mkfiles/vc10/yasm.sln`, selecting Win32/x64 and debug/release, configuring `vsyasm.exe`, and installing `yasm.props`, `yasm.targets`, and `yasm.xml`.

## Control Flow
A user downloads Yasm, opens the VC10 solution, builds binaries, places or points Visual Studio at `vsyasm.exe`, installs custom build files, enables Yasm under Build Customisations, then configures `.asm` files through property pages.

## Dependencies
Depends on Visual Studio 2010, optional Windows SDK for Express 64-bit tools, MSBuild customization directories, and the vc10 project files.

## Integration Points
Integrates Yasm into Visual Studio as both standalone binaries and an assembler tool for C++ projects.

## Risks
Some paths are version- and installation-specific. The linker limitation for absolute addresses in DLL builds is a behavioral caveat users must handle in assembly source.

## Test/Build Signals
The signal is successful VC10 solution build and successful assembly of `.asm` files through the Visual Studio custom tool.
