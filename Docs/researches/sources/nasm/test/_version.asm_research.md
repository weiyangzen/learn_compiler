# Research: sources/nasm/test/_version.asm

## Purpose
`_version.asm` is a dummy test fixture that records NASM version output from the `-v` command.

## Important APIs/Data Structures
The file contains only test metadata: `Testname=version`, `Arguments=-v`, and `Files=stdout`, plus a comment explaining the dummy role.

## Control Flow
No assembly is performed for source contents; the harness invokes NASM with `-v` and captures stdout.

## Dependencies
It depends on the test harness honoring `;Testname` metadata and NASM supporting `-v`.

## Integration Points
`performtest.pl` includes this fixture in version tracking so golden test outputs can document the assembler version used.

## Risks
Version strings naturally change across releases, so this test is metadata capture rather than a stable semantic regression. Treating it as strict invariant can cause expected diffs during version bumps.

## Test/Build Signals
The signal is successful NASM invocation with version text on stdout and no required binary output.
