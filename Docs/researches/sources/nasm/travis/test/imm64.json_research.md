# Research: sources/nasm/travis/test/imm64.json

## Purpose
This Travis test manifest defines runner metadata for: Test imm64 operations (-Ox); Test imm64 operations (-O1); Test imm64 operations (-O0).

## Important APIs/Data Structures
- Top-level structure: manifest array with 3 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids: `imm64`; formats: `bin`; options: `-Ox`, `-O1`, `-O0`.
- Targets map expected artifacts and streams: `output:imm64-ox.bin`, `stderr:imm64-ox.stderr`, `output:imm64-o1.bin`, `stderr:imm64-o1.stderr`, `output:imm64-o0.bin`, `stderr:imm64-o0.stderr`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/imm64.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:imm64-ox.bin`, `stderr:imm64-ox.stderr`, `output:imm64-o1.bin`, `stderr:imm64-o1.stderr`, `output:imm64-o0.bin`, `stderr:imm64-o0.stderr`.
- Assembly format coverage: `bin`; assembler options: `-Ox`, `-O1`, `-O0`.
