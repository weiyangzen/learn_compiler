# Research: sources/nasm/travis/test/keylocker.json

## Purpose
This Travis test manifest defines runner metadata for: Test AES Key Locker instructions (-Ox); Test Key Locker instructions (-O0).

## Important APIs/Data Structures
- Top-level structure: manifest array with 2 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`, `update`.
- Test ids: `keylocker`; formats: `bin`; options: `-Ox -DSRC`, `-O0 -DBIN`.
- Targets map expected artifacts and streams: `output:keylocker.bin`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/keylocker.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:keylocker.bin`.
- Assembly format coverage: `bin`; assembler options: `-Ox -DSRC`, `-O0 -DBIN`.
