# Research: sources/llvm-project/openmp/tools/omptest/src/InternalEvent.cpp

## Purpose
This source implements string formatting for ompTest internal events and the hex-format helper used in diagnostics.

## Important APIs/data structures
It implements `util::makeHexString` and `toString` overrides for assertion sync points, thread, parallel, work, dispatch, task create, implicit task, sync region, target, EMI target/data/submit, device, buffer, buffer record, and buffer deallocation events.

## Control flow
`makeHexString` formats zero pointers as `(nil)`, optionally emits `0x`, pads to a requested byte width, and reuses a thread-local `ostringstream`. Each `toString` method builds a concise message from stored event fields. `BufferRecord::toString` switches on `Record.type` and formats target, data op, submit, or unsupported records.

## Dependencies
It includes `InternalEvent.h`, `<iomanip>`, and `<sstream>`, and uses OMPT record structures from the header.

## Integration points
`OmptAssertEvent::toString` delegates to these methods. `Logging.cpp` uses those strings in event mismatch diagnostics and event reporting.

## Risks
Some string prefixes are noted as inconsistent by TODO comments. Buffer record duration formatting subtracts record start time from end time and assumes valid timing data for those record variants.

## Test/build signals
Build success validates all declared `toString` methods. Runtime signal is useful diagnostic output for assertions, especially target and device tracing records.
