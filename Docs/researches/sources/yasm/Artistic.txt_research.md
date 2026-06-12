# Research: sources/yasm/Artistic.txt

## Purpose
This file records the Artistic License text used as part of Yasm's licensing documentation.

## Important APIs/Data Structures
Its important structure is legal prose defining terms, permissions, distribution conditions, naming constraints, and warranty disclaimer. There are no program APIs.

## Control Flow
The file is consumed as documentation or distribution material, not executed.

## Dependencies
Depends only on packaging/build files that include it in distribution lists, such as Yasm's `Makefile.am`.

## Integration Points
Integrates with license compliance and source distribution artifacts.

## Risks
Editing license text can have legal consequences and should be avoided unless updating licensing intentionally with project authority.

## Test/Build Signals
Build signal is inclusion in `make dist`; review signal is exact presence in release archives.
