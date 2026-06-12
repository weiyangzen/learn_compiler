# Research: sources/nasm/travis/test/fwdoptpp.json

## Purpose
This Travis test manifest defines runner metadata for: Test jmp optimization; Test warning directive; Test error directive; Test fatal directive.

## Important APIs/Data Structures
- Top-level structure: manifest array with 4 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`, `error`.
- Test ids: `fwdoptpp`; formats: `bin`; options: `-Ox`, `-O0 -DWARNING`, `-O0 -DERROR`, `-O0 -DFATAL`.
- Targets map expected artifacts and streams: `output:fwdoptpp.bin`, `output:fwdoptpp.warning.bin`, `stderr:fwdoptpp.warning.stderr`, `stderr:fwdoptpp.error.stderr`, `stderr:fwdoptpp.fatal.stderr`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/fwdoptpp.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:fwdoptpp.bin`, `output:fwdoptpp.warning.bin`, `stderr:fwdoptpp.warning.stderr`, `stderr:fwdoptpp.error.stderr`, `stderr:fwdoptpp.fatal.stderr`.
- Assembly format coverage: `bin`; assembler options: `-Ox`, `-O0 -DWARNING`, `-O0 -DERROR`, `-O0 -DFATAL`.
