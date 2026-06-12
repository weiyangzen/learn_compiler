# Research: sources/nasm/contrib/MSVC6.txt

## Purpose
Documents how to use NASM from Microsoft Visual C++ 6.0 custom build steps for `.asm` files.

## Important APIs/data structures
No code APIs or data structures. The key command is `nasmw.exe -fwin -o $(OUTDIR)\$(InputName).obj $(InputName).asm`, with output `$(OUTDIR)\$(InputName).obj`.

## Control flow
The document gives a manual workflow: add an `.asm` source file, open settings, enable custom build behavior, then enter command and output fields.

## Dependencies
Depends on MSVC6 project UI behavior and `nasmw.exe` being available in the build environment.

## Integration points
Bridges NASM assembly output into Visual Studio's object-file build pipeline for legacy Windows projects.

## Risks
The instructions are for a legacy IDE and target `-fwin`; modern Visual Studio workflows, x64 targets, or different object formats may need different commands.

## Test/build signals
Validation is a successful MSVC build where changing the `.asm` file causes the custom step to regenerate the expected `.obj` and link it into the project.
