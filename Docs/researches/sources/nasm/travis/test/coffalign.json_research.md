# Research: sources/nasm/travis/test/coffalign.json

## Purpose
This Travis test manifest defines runner metadata for: Test coff alignment.

## Important APIs/Data Structures
- Top-level structure: manifest array with 1 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`.
- Test ids: `coffalign`; formats: `win64`; options: `-Ox`.
- Targets map expected artifacts and streams: `output:coffalign.obj`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- A single entry represents one assembly/check pass for the associated fixture.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/coffalign.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:coffalign.obj`.
- Assembly format coverage: `win64`; assembler options: `-Ox`.
