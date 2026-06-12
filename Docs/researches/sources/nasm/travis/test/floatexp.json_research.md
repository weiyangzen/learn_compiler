# Research: sources/nasm/travis/test/floatexp.json

## Purpose
This Travis test manifest defines runner metadata for: Test of floating-point formats (-Ox); Test of floating-point formats (-O0).

## Important APIs/Data Structures
- Top-level structure: manifest array with 2 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids: `floatexp`; formats: `bin`; options: `-Ox`, `-O0`.
- Targets map expected artifacts and streams: `output:floatexp-ox.bin`, `output:floatexp-o0.bin`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/floatexp.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:floatexp-ox.bin`, `output:floatexp-o0.bin`.
- Assembly format coverage: `bin`; assembler options: `-Ox`, `-O0`.
