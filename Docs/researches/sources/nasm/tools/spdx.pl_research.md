# Research: sources/nasm/tools/spdx.pl

## Purpose
Perl migration utility that converts verbose in-file copyright comment blocks to SPDX license/copyright headers while trimming trailing whitespace.

## Important APIs/Data Structures
CLI takes file paths. Important routine stripcom normalizes comment barrier lines. State variables include @lines, $copy, $ctail, $cpfx, and $modified.

## Control Flow
For each file, it reads lines, detects copyright block starts and tails, removes the old block, preserves shebang/emacs mode headers, inserts SPDX-License-Identifier and copyright lines, trims final blank lines, and rewrites modified files.

## Dependencies
Depends on Perl and readable/writable text files. It assumes NASM copyright blocks use recognizable comment prefixes and endings.

## Integration Points
Used for source-license cleanup across the NASM tree.

## Risks
Pattern matching is heuristic; unusual comments can be missed or incorrectly transformed. It rewrites files in place.

## Test/Build Signals
Successful run exits 0 and leaves concise SPDX headers with no trailing whitespace changes pending beyond intended rewrites.
