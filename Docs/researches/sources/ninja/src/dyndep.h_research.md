# Research: sources/ninja/src/dyndep.h

## Purpose

Declares data structures and loader API for Ninja dyndep files, which add build dependencies discovered after the initial manifest parse.

## Important APIs/Data Structures

`Dyndeps` stores `used_`, `restat_`, `implicit_inputs_`, and `implicit_outputs_`. `DyndepFile` maps `Edge*` to `Dyndeps`. `DyndepLoader` stores `State*`, `DiskInterface*`, and optional explanations.

## Control Flow

The API exposes two `LoadDyndeps` overloads: one internalizes a temporary `DyndepFile`, and one fills a caller-owned file object for inspection or testing.

## Dependencies

Depends on STL containers and forward declarations for graph/state/disk types, plus `explanations.h` for optional debug reporting.

## Integration Points

Forms the contract between `dyndep_parser.cc`, `graph.cc`, and graph visualization; parsed dyndep records are keyed by the producing edge, not by output string.

## Risks

Because `DyndepFile` stores raw graph pointers, it assumes the `State` and its `Edge`/`Node` storage outlive loaded dyndep data.

## Test/Build Signals

Compile-time signal is inclusion by graph and parser code; behavioral signals are parser and graph dyndep unit tests.
