# Research: sources/nasm/version.pl

## Purpose
This Perl utility reads a NASM version string from stdin, parses it, and emits version metadata in several build-system formats.

## Important APIs/Data Structures
The script accepts one output selector argument: `h`, `mac`, `sed`, `make`, `nsis`, `id`, `xid`, or `docsrc`. Parsed components include major, minor, optional subminor, optional patchlevel, release-candidate state, tail, snapshot number, numeric `NASM_VERSION_ID`, and a mangled version string.

## Control Flow
It strips whitespace from the first stdin line, parses `<major>.<minor>[.<subminor>][plN|.N|rcN]<tail>`, detects snapshot tails of the form `-digits`, and normalizes RC versions by shifting to the previous release slot with patchlevel plus 90. It then computes the 32-bit version ID and branches on the requested output format to print C macros, NASM macros, sed substitutions, make variables, NSIS definitions, raw IDs, or documentation macros.

## Dependencies
It depends only on core Perl and stdin/argv. Generated outputs are consumed by NASM headers, macro files, make/autoconf substitutions, installer metadata, and documentation generation.

## Integration Points
Build rules can pipe the repository version file into this script to generate `version.h`, `version.mac`, configure substitutions, and package version metadata. The macro names listed in comments are part of the public build contract.

## Risks
Version parsing is regex-based and assumes a narrow string grammar. RC normalization mutates major/minor/subminor values, so edge cases around `0.0rcN` could underflow. The `nsis` branch prints `MAJOR_VER` from `$nmin`, which is notable and may be intentional legacy behavior or a bug.

## Test/Build Signals
Good signals are deterministic generated output for representative inputs like `2.16.03`, `2.17rc1`, and snapshot tails such as `2.17-20240601`. Unknown output selectors should fail with `Unknown output`.
