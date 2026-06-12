# Research: sources/yasm/Mkfiles/vs/readme.vs.txt

## Purpose
This document describes building Yasm with Visual Studio 2019 and later and using `vsyasm.exe` through Visual Studio build customisations.

## Important APIs/Data Structures
Important instructions cover opening `Mkfiles/vs/yasm.sln`, selecting Win32/x64 and debug/release, setting `YASMPATH` or copying `vsyasm.exe`, and installing `yasm.props`, `yasm.targets`, and `yasm.xml`.

## Control Flow
The workflow builds the solution, exposes `vsyasm.exe`, enables Yasm in project Build Customisations, and assigns `.asm` files to the Yasm Assembler property page.

## Dependencies
Depends on modern Visual Studio, the `Mkfiles/vs` solution/project files, and MSBuild customization support.

## Integration Points
Integrates Yasm with current Visual Studio C++ project builds as a custom assembler tool.

## Risks
The document keeps the same linker warning about absolute addresses in DLL builds. Customization directory locations are less explicit than older readmes, so users may need to locate their MSBuild install path.

## Test/Build Signals
Successful solution build and successful Visual Studio assembly of `.asm` files are the practical signals.
