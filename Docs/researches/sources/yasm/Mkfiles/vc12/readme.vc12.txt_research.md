# Research: sources/yasm/Mkfiles/vc12/readme.vc12.txt

## Purpose
This document describes building Yasm with Microsoft Visual Studio 2013 and using `vsyasm.exe` as a Visual Studio assembler integration.

## Important APIs/Data Structures
Important instructions cover downloading Yasm, opening `Mkfiles/vc12/yasm.sln`, choosing Win32/x64 and debug/release, setting `YASMPATH` or copying `vsyasm.exe`, and installing `yasm.props`, `yasm.targets`, and `yasm.xml` into MSBuild customization paths.

## Control Flow
The workflow is manual: open the solution, build the desired configuration, expose `vsyasm.exe` to Visual Studio, enable the Yasm build customization on a project, and assign `.asm` files to the Yasm Assembler tool.

## Dependencies
Depends on Visual Studio 2013, the matching `vc12` project files, MSBuild customisation support, and Windows filesystem paths for tool discovery.

## Integration Points
Integrates Yasm with Visual Studio C++ projects and documents the custom build tool path for assembler files.

## Risks
The text inherits some older wording from earlier Visual Studio versions, so headings/path examples should be checked when updating. It also warns about linker issues with absolute addresses in DLL builds.

## Test/Build Signals
Successful opening/building of the `vc12` solution and assembly of `.asm` files in Visual Studio are the practical signals.
