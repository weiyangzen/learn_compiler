# Research: sources/llvm-project/polly/utils/jscop2cloog.py

## Purpose

`jscop2cloog.py` translates a Polly JSCoP JSON file into CLooG-style textual input containing context, statement domains, and scattering schedules.

## Important APIs and Data Structures

The script defines `getDomains(scop)`, `getSchedules(scop)`, `writeCloog(scop)`, and `__main__()`. It expects a JSCoP dictionary with `context` and `statements`, where each statement has `domain` and `schedule` strings.

## Control Flow

`__main__()` parses one input file using vendored/stdlib `argparse`, loads JSON, and calls `writeCloog()`. `writeCloog()` fills a fixed CLooG template with the context, per-statement domain blocks, and per-statement schedule blocks, then prints it.

## Dependencies

It depends on Python `argparse`, `json`, `os`, and Python 2 features such as `type=file` and bare `print` statements.

## Integration Points

The script bridges Polly's JSCoP export format to external CLooG/iscc-style experimentation workflows.

## Risks

The code assumes exact JSCoP keys and Python 2 runtime behavior. It performs no schema validation and imports `os` without using it.

## Test and Build Signals

Signals are successful execution on a representative `.jscop` file, valid CLooG input formatting, and correct statement counts matching the JSON `statements` array.
