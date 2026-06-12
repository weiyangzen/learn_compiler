# Research: sources/llvm-project/polly/utils/pyscop/jscop2iscc.py

## Purpose

`jscop2iscc.py` converts a JSCoP JSON file into an iscc script that defines domains, read/write access relations, schedules, and dependence/scheduling commands.

## Important APIs and Data Structures

The script defines `printDomain(scop)`, `printAccesses(scop)`, `printSchedule(scop)`, and `__main__()`. It uses `isl.USet` and `isl.UMap` wrappers to union statement domains, read accesses, write accesses, and schedules.

## Control Flow

The main function parses one input file, loads JSON, prints `D`, `R`, `W`, and `S` assignments, then emits iscc commands to restrict accesses by the domain, compute last-write-before-read dependences under the schedule, and request a dependence-respecting schedule.

## Dependencies

It depends on Python 2 `argparse` behavior, `json`, `os`, and the local `isl` ctypes module from the same `pyscop` utility area.

## Integration Points

It integrates Polly JSCoP dumps with iscc-based dependence and schedule experimentation.

## Risks

The code assumes access dictionaries contain `kind` and `relation`, and only recognizes `read` and `write`. It has no schema validation, uses Python 2 print syntax, and inherits all risks of the local ISL ctypes bindings.

## Test and Build Signals

Signals are syntactically valid iscc output, correct unioning of multiple statement relations, and plausible `Dep` results when fed into iscc.
