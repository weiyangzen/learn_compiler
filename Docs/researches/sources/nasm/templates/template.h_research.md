# Research: sources/nasm/templates/template.h

## Purpose
`template.h` is a C header template with SPDX boilerplate, an include guard placeholder, and a default include of `compiler.h`.

## Important APIs/Data Structures
The visible API surface is the placeholder guard `FILENAME_H`, the include of `compiler.h`, and a comment marker where declarations should be added.

## Control Flow
The only control flow is preprocessor include-guard handling: first inclusion defines `FILENAME_H`, includes `compiler.h`, and reaches the placeholder area; later inclusions skip the body.

## Dependencies
It depends on the project `compiler.h` header and the convention that copied headers should rename the include guard to match the final filename.

## Integration Points
New NASM headers can start from this file to inherit compiler portability definitions and consistent license metadata.

## Risks
Leaving `FILENAME_H` unchanged in copied headers can create include-guard collisions. Keeping the placeholder comment without real declarations can make an apparently present header provide no useful interface.

## Test/Build Signals
A copied header should compile cleanly when included multiple times, have a unique guard, and pass license/header checks. This template itself has no runtime tests.
