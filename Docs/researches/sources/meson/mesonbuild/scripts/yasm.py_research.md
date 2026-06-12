# Research: sources/meson/mesonbuild/scripts/yasm.py

## Purpose
Wraps a yasm assembler command to compile once and then generate a dependency file with `-M`.

## Important APIs/Data Structures
`run(args) -> int` parses `--depfile` and treats the remaining args as the yasm command.

## Control Flow
The wrapper runs the yasm command normally. If compilation succeeds, it runs the same command with `-M`, captures stdout, and writes that output to the requested depfile in binary mode.

## Dependencies
Uses standard `argparse` and `subprocess`; external dependency is yasm or a yasm-compatible assembler command.

## Integration Points
Used by Meson build rules that need assembler dependency output separate from compilation.

## Risks
The second invocation must be safe and must not overwrite outputs unexpectedly. `--depfile` is assumed present. Any command-specific behavior around `-M` is delegated to yasm.

## Test/Build Signals
Successful runs return `0`, produce the object output from the first command, and write a depfile from the second. Tests should cover compile failure, dep generation failure, and depfile content.
