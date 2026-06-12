# Research: sources/rust/src/tools/miri/bench-cargo-miri/string-replace/data.json

## Purpose

`data.json` is the static text payload embedded by the string replacement benchmark. It contains an array of user-like JSON objects with fields such as identifiers, contact data, `gender`, registration timestamps, coordinates, and favorite fruit.

## Important APIs and Data Structures

The important data structure is a JSON array of object records. The benchmark does not deserialize it; it treats the file as raw UTF-8 text through `include_str!` and searches for the substring `female`.

## Control Flow

There is no executable flow in the JSON file. At compile time, `include_str!("../data.json")` embeds the whole file into the benchmark binary; at runtime, `str::replace` scans and copies the content into a new string.

## Dependencies

It depends on valid UTF-8 source inclusion and on the adjacent `string-replace/src/main.rs` benchmark. No JSON parser is required for the actual workload.

## Integration Points

This file integrates with the benchmark as its workload size and substring distribution. The number and placement of `female` occurrences directly affect replacement cost and allocation behavior.

## Risks

The file is formatted as one long JSON line, which makes review of accidental data changes harder. Removing all target substrings or shrinking the file would weaken the benchmark signal.

## Test and Build Signals

Signals are successful compilation of `include_str!` and completion of the string replacement benchmark. JSON validity is useful for maintainability but not required by the current runtime code.
