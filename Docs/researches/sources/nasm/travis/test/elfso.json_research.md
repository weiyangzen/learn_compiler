# Research: sources/nasm/travis/test/elfso.json

## Purpose
This Travis test manifest defines runner metadata for: Test elf shared library (-Ox); Test elf shared library (-O0).

## Important APIs/Data Structures
- Top-level structure: manifest array with 2 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids: `elfso`; formats: `elf32`; options: `-Ox`, `-O0`.
- Targets map expected artifacts and streams: `output:elfso-ox.o`, `stderr:elfso-ox.stderr`, `output:elfso-o0.o`, `stderr:elfso-o0.stderr`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/elfso.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:elfso-ox.o`, `stderr:elfso-ox.stderr`, `output:elfso-o0.o`, `stderr:elfso-o0.stderr`.
- Assembly format coverage: `elf32`; assembler options: `-Ox`, `-O0`.
