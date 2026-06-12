# Research: sources/yasm/BSD.txt

## Purpose
This file records BSD-style license texts and NASM-related licensing notes included in Yasm's distribution.

## Important APIs/Data Structures
The content consists of redistribution conditions, warranty disclaimers, endorsement restrictions, and NASM simplified BSD license text. There are no code APIs.

## Control Flow
It is static documentation read by users and packagers.

## Dependencies
Depends on distribution metadata such as `Makefile.am` for inclusion in tarballs.

## Integration Points
Integrates with license compliance for Yasm and bundled or derived components.

## Risks
License text should not be reformatted or edited casually because downstream compliance tooling may compare it exactly or rely on known wording.

## Test/Build Signals
`make dist` inclusion and release package review are the relevant signals.
