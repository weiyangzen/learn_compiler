# Research: sources/nasm/travis/test/jmpxx.json

## Purpose
This Travis test manifest defines runner metadata for: Test combinations of jump instructions (-Ox, 16 bits); Test combinations of jump instructions (-O0, 16 bits); Test combinations of jump instructions (-O1, 16 bits); Test combinations of jump instructions (-Ox, 32 bits); Test combinations of jump instructions (-O0, 32 bits); Test combinations of jump instructions (-O1, 32 bits); Test combinations of jump instructions (-Ox, 64 bits); Test combinations of jump instructions (-O0, 64 bits); Test combinations of jump instructions (-O1, 64 bits).

## Important APIs/Data Structures
- Top-level structure: manifest array with 9 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids: `jmpxx`; formats: `bin`; options: `--bits 16 -Ox`, `--bits 16 -O0`, `--bits 16 -O1`, `--bits 32 -Ox`, `--bits 32 -O0`, `--bits 32 -O1`, `--bits 64 -Ox`, `--bits 64 -O0`, `--bits 64 -O1`.
- Targets map expected artifacts and streams: `output:jmpxx-ox.bin16`, `output:jmpxx-o0.bin16`, `output:jmpxx-o1.bin16`, `output:jmpxx-ox.bin32`, `output:jmpxx-o0.bin32`, `output:jmpxx-o1.bin32`, `output:jmpxx-ox.bin64`, `output:jmpxx-o0.bin64`, `output:jmpxx-o1.bin64`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/jmpxx.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:jmpxx-ox.bin16`, `output:jmpxx-o0.bin16`, `output:jmpxx-o1.bin16`, `output:jmpxx-ox.bin32`, `output:jmpxx-o0.bin32`, `output:jmpxx-o1.bin32`, `output:jmpxx-ox.bin64`, `output:jmpxx-o0.bin64`, `output:jmpxx-o1.bin64`.
- Assembly format coverage: `bin`; assembler options: `--bits 16 -Ox`, `--bits 16 -O0`, `--bits 16 -O1`, `--bits 32 -Ox`, `--bits 32 -O0`, `--bits 32 -O1`, `--bits 64 -Ox`, `--bits 64 -O0`, `--bits 64 -O1`.
