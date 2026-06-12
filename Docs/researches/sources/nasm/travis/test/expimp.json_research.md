# Research: sources/nasm/travis/test/expimp.json

## Purpose
This Travis test manifest defines runner metadata for: Test of explicitly and implicitly sized operands (-O0); Test of explicitly and implicitly sized operands (-O1); Test of explicitly and implicitly sized operands (-Ox); Test of explicitly and implicitly sized operands (-O0 error).

## Important APIs/Data Structures
- Top-level structure: manifest array with 4 test entry/entries.
- Entry fields observed: `description`, `id`, `format`, `source`, `option`, `target`, `ref`, `error`.
- Test ids: `expimp`; formats: `bin`; options: `-O0`, `-O1`, `-Ox -DERROR`, `-O0 -DERROR`.
- Targets map expected artifacts and streams: `output:expimp-o0.bin`, `stderr:expimp-o0.stderr`, `output:expimp-o1.bin`, `stderr:expimp-o1.stderr`, `stderr:expimp-ox-error.stderr`, `stderr:expimp-o0-error.stderr`.

## Control Flow
- The Travis test harness reads each entry, invokes NASM on the named `source` with the requested `format` and `option`, then compares each listed target artifact.
- Multiple entries intentionally rerun the same fixture under different optimization, warning, error, or object-format settings.

## Dependencies
- Depends on the NASM Travis test runner understanding `description`, `id`, `format`, `source`, `option`, and `target` keys.
- Referenced listed source files: `sources/nasm/travis/test/expimp.asm`.

## Integration Points
- Integrates the fixture into automated regression testing by binding source input to expected binary/object/stderr/stdout artifacts.
- The `format` and `option` fields select the NASM backend and optimizer/preprocessor behavior under test.

## Risks
- Manifest drift can silently test the wrong assembler mode, especially when options differ only by optimizer level or warning toggles.
- Expected stderr/stdout targets are part of the contract; omitting them can turn diagnostic regressions into false passes.

## Test/Build Signals
- Declares output comparison targets: `output:expimp-o0.bin`, `stderr:expimp-o0.stderr`, `output:expimp-o1.bin`, `stderr:expimp-o1.stderr`, `stderr:expimp-ox-error.stderr`, `stderr:expimp-o0-error.stderr`.
- Assembly format coverage: `bin`; assembler options: `-O0`, `-O1`, `-Ox -DERROR`, `-O0 -DERROR`.
