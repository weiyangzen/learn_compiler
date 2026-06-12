# Research: sources/yasm/Mkfiles/vc9/readme.vc9.txt

## Purpose
This document explains how to build Yasm with Visual Studio 2008/VC9 and how to convert projects for Visual Studio 2005/VC8.

## Important APIs/Data Structures
Important procedures include opening `Mkfiles/vc9/yasm.sln`, selecting Win32/x64 and debug/release, copying Yasm binaries into VC compiler paths, installing `yasm.rules`, configuring `.asm` files, and using `vc98_swap.py` to toggle solution/project file versions.

## Control Flow
The user builds from the VC9 solution, installs the assembler or rule file into Visual Studio locations, enables custom build rules, and optionally runs the Python converter from `Mkfiles/vc9` for VC8 compatibility.

## Dependencies
Depends on Visual Studio 2008, optional 64-bit tools, Visual Studio project defaults, Python for `vc98_swap.py`, and vc9 project files.

## Integration Points
Integrates Yasm with pre-MSBuild Visual Studio custom build rules and documents legacy VC8 conversion.

## Risks
Hardcoded Windows paths may not match all installations. Recursive conversion can affect unintended project files if run in the wrong directory. The linker absolute-address caveat applies to DLL builds.

## Test/Build Signals
Successful VC9 solution builds and successful `.asm` custom-rule assembly are the validation signals.
