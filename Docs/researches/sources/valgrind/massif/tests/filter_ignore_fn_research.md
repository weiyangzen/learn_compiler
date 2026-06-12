# Research: sources/valgrind/massif/tests/filter_ignore_fn

## Purpose
This shell filter normalizes Massif output for tests that include complex `--ignore-fn` arguments and compiler-dependent type spelling.

## Important APIs and Data Structures
- Uses `awk`.
- Applies substitutions only while processing lines matching `Massif arguments`.

## Control Flow
- The script rewrites type spellings such as `unsigned int`, `unsigned long`, `char const`, and template spacing.
- It removes `--ignore-fn=...` arguments from the displayed Massif arguments line.
- All lines are printed after optional normalization.

## Dependencies
- Depends on POSIX shell and `awk`.
- Runs as a regression output postprocessor.

## Integration Points
- Allows Massif ignore-function tests to compare output across compilers and platforms where demangled signatures differ.

## Risks
- The filter intentionally hides ignore-function arguments, so it can mask regressions in argument display formatting.
- Substitutions are narrow and may need updates for new compiler demangling variants.

## Test/Build Signals
- Passing tests show stable expected output despite platform spelling differences in function signatures.
