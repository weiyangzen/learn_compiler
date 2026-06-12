# Research: sources/llvm-project/polly/utils/argparse.py

## Purpose

`argparse.py` is a vendored implementation of Python's argparse-style command-line parser, likely kept for older Python compatibility in Polly utility scripts.

## Important APIs and Data Structures

Public APIs include `ArgumentParser`, `ArgumentError`, `ArgumentTypeError`, `Namespace`, `Action`, `FileType`, `HelpFormatter`, `RawDescriptionHelpFormatter`, `RawTextHelpFormatter`, and `ArgumentDefaultsHelpFormatter`. Internal structures include action registries, option-string maps, argument groups, mutually exclusive groups, parser actions, and sentinel constants such as `SUPPRESS`, `OPTIONAL`, `ZERO_OR_MORE`, `ONE_OR_MORE`, `PARSER`, and `REMAINDER`.

## Control Flow

Users construct an `ArgumentParser`, register positional/optional actions with `add_argument()`, then call `parse_args()` or `parse_known_args()`. Parsing classifies tokens as options or positionals, matches them against nargs patterns, converts values, checks choices/conflicts/required groups, invokes action objects, and returns a populated `Namespace`.

## Dependencies

It depends only on Python standard modules: `copy`, `os`, `re`, `sys`, `textwrap`, `gettext`, and compatibility fallbacks for `set`, `basestring`, and `sorted`.

## Integration Points

It can be imported by Python utilities in environments where stdlib argparse is absent or incompatible.

## Risks

The implementation is old and Python-2-oriented. Divergence from modern stdlib argparse, deprecated `version` handling, and subtle parsing edge cases are the main maintenance risks.

## Test and Build Signals

Useful signals are CLI utilities parsing expected positional/options combinations, correct help output, proper `@file` expansion, and compatibility under the Python versions that still run these Polly scripts.
